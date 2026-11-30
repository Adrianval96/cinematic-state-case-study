# Building a production print shop, solo

Next.js, Payload CMS, Stripe, and fulfilment driven by webhooks.

I designed and built [cinematicstatephotography.com](https://cinematicstatephotography.com), a photography portfolio with a print shop behind it, and I run it on my own. An order goes from Stripe checkout to a print-on-demand order at Printful, and the buyer gets a confirmation email and a shipping email along the way.

| | |
|---|---|
| **Stack** | Next.js App Router · Payload CMS 3 · Postgres (Neon) · Stripe Embedded Checkout · Printful · Resend · Vercel |
| **Process** | 384 integration tests · about 300 merged pull requests · staging and production pipelines · feature-flagged rollouts |
| **Status** | The site is live. The shop is built and sits behind a feature flag until the print collection is ready. |

The application repository is private, so the code is quoted here. The excerpts are from November 2026 and trimmed for length.

This page covers the four parts of the build that took the most thought.

## 1. Prices in five currencies

Prints are priced in AUD, and buyers are in Europe, the UK, Canada and the US. I ruled out two simple options. A hardcoded price per currency goes out of date as exchange rates move. Showing only AUD leaves the buyer to work out the conversion.

So AUD is the only stored price. Every other price is calculated from exchange rates that are cached for 24 hours. If the rate service fails, a set of fallback rates is used and the order is flagged as priced on stale rates. The flag is saved in Stripe's session metadata and on the order record, so I can find those orders later.

```ts
async function fetchRates(): Promise<CurrencyRateResult> {
  try {
    const response = await fetch(
      'https://api.frankfurter.app/latest?from=AUD&to=EUR,GBP,CAD,USD',
    )
    if (!response.ok) {
      return { rates: FALLBACK_RATES, isStale: true }
    }
    const data = await response.json()
    return { rates: data.rates as FxRates, isStale: false }
  } catch {
    return { rates: FALLBACK_RATES, isStale: true }
  }
}

export const getCurrencyRate = unstable_cache(fetchRates, ['currency-rate'], {
  revalidate: 86400,
})
```

Converted prices are rounded to end in .99, so €48.37 becomes €48.99:

```ts
export function snapToValidPrice(rawPrice: number): number {
  return Math.floor(rawPrice) + 0.99
}
```

The buyer's default currency is chosen on the server from their IP address, and a switcher saves their own choice in the browser. Shipping used to work differently: each zone had a fixed rate per currency, which meant two ways of converting money on one page. I removed the currency column with a migration and made shipping AUD-based as well, so everything on the page is converted the same way.

The cost of this design is that non-AUD prices change when the exchange rate does. The alternative is a fixed price list per currency, which means five lists to maintain for a small catalog. I chose the moving prices.

## 2. A cart that holds no prices

The cart stores a variant ID, a product slug, a quantity and a timestamp for each line, and nothing else. Prices shown in the cart come from one server endpoint. At checkout the server looks up the whole cart in the CMS again and builds the Stripe line items itself. A buyer who edits localStorage changes nothing, because the browser never supplies a price.

One case needed care: a product archived after it was added to the cart and before payment. The cart marks that line "No longer available". If the buyer reaches checkout anyway, the checkout route returns a `409` and sends them back to the cart, which already shows the message:

```ts
const { resolved, dropped } = await resolveCartItems(items)
if (dropped.length > 0) {
  return NextResponse.json({ error: 'cart_changed' }, { status: 409 })
}
```

An earlier design returned a list of the dropped items and showed a separate screen for them. I removed it, because the case is rare and the cart already handles it.

## 3. Stripe's embedded checkout on a dark site

Stripe Embedded Checkout is white by default, and CSS cannot reach inside its iframe. The only way to theme it from code is `branding_settings`, a set of hex values passed when the session is created. The site uses a warm ink background, `#0b0a09`, with bone text, `#ece5d8`, and the checkout page background and Pay button take those two values. The form panel stays white, because `branding_settings` cannot colour it. Matching it fully would mean replacing the embed with a custom form styled through Stripe's Appearance API, and I have not built that.

The second problem was when to create the session. The page first created a Stripe session on load, so every visit left an unused session and a pending order row. Now a "Ship to" country selector comes before the embed, because the session includes one calculated shipping rate and needs the destination first. The session is created only when the buyer clicks "Proceed to payment", and the country is locked so that it cannot differ from the one the rate was calculated for:

```ts
shipping_address_collection: {
  allowed_countries: [country],
},
shipping_options: [
  {
    shipping_rate_data: {
      type: 'fixed_amount',
      fixed_amount: { amount: quote.shipping, currency },
      display_name: SHIPPING_DISPLAY_NAME,
    },
  },
],
```

A visit to the checkout page now creates nothing. Proceeding creates one session and one pending order.

## 4. Fulfilment driven by webhooks

The redirect to the success page does not prove that a payment happened, so that page sends no email and changes no data. Payment is confirmed by Stripe's signed `checkout.session.completed` webhook. The handler verifies the signature, finds the order by its unique, indexed `stripeSessionId`, and checks that it is still `pending`, so a webhook delivered twice does nothing the second time.

```ts
async function handleCheckoutCompleted(session: Stripe.Checkout.Session): Promise<void> {
  const order = await findOrderByStripeSessionId(session.id)
  if (!order) {
    console.error(`[Stripe webhook] No order found for session ${session.id}`)
    return
  }

  if (order.status !== ORDER_STATUS.PENDING) {
    return
  }
  // … mark paid, send the confirmation email, then fulfil
}
```

The amounts were calculated on the server when the session was created and saved on the pending order at that point. The webhook marks the order `paid` and takes the payment reference, email and shipping address from Stripe's event, and none of it from the browser.

Fulfilment comes next. The handler creates the Printful order. If that succeeds, the order becomes `fulfilled`. If it fails, the order becomes `paid_unfulfilled` and I get an alert. The failure is caught and recorded, so an outage at Printful does not make Stripe keep retrying the webhook.

For now, Printful orders are created as drafts and I confirm them by hand. Drafts are free and can be cancelled, and automatic confirmation will wait until I have hardened this path.

Printful's own webhooks, which are also signature-checked, finish the process. `package_shipped` sends the buyer a tracking email. `order_failed` sends me an alert that needs action, so an order marked `fulfilled` cannot fail to ship without my knowing.

## How I work

Every change goes through a named branch, a small pull request, integration tests, a type check and a linter. Merging deploys to staging, and a version tag deploys to production. Feature flags are stored in the CMS and hide anything unfinished, which let me build the shop on the live site without buyers seeing it.
