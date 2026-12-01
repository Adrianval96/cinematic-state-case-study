# My background and how I work with AI

This page goes with the [case study](README.md) of the print shop I built for cinematicstatephotography.com.

## Background

I worked at Mercadona, in the online business, from December 2021 to April 2024, on two teams.

Most of my time was in the Organization team. We built internal tools for warehouse managers to manage their staff: schedules, holidays and employee status, integrated with Mercadona's central legacy software, which sits outside the online business. Another project estimated how many employees each warehouse would need on every shift of every day of a month. We were responsible for those predictions and used data to guide our decisions.

For a shorter time I was a frontend engineer in the developer experience team. I built a new tool for the company's developers to manage deployments, roll back and check deployment status.

Across both teams I worked closely with product on every product decision. Roughly 30 to 40% of my time went to product meetings and to discussing decisions and processes.

Before Mercadona I was a backend engineer at Nexum and at a small agency. With my freelance work since 2024, that is about six years of building software professionally.

## From long prompts to a process

I started my personal project to get back into development and to put those skills to work on something of my own. I started working with AI at the same time.

At first it was detailed, hands-on implementation: long prompts and a lot of time steering the models. My mistakes were being too vague and giving agents too much freedom over what to do. I fixed that by adding a spec step, and that step grew into a full AI product team that helps at each part of the workflow.

## How a feature gets built

Today a feature goes from idea to merge like this:

1. **Product and design.** We build prototypes and work out how the feature should be shaped and which user flows to allow. After a lot of back and forth we have a handoff.
2. **Lead.** A lead agent reads the handoff and works with me at a more technical level to decide what has to be done at each step. There is back and forth here too, and I steer the model where needed.
3. **Planner.** We discuss the best route to build the feature, as parallel or sequential pieces of work.
4. **Orchestrator.** It takes the plan and starts the agents that develop, verify, review and test each piece.
5. **Me.** I check the pull requests myself and verify the work by hand and by eye. When a pull request merges, the orchestrator starts the next piece that was waiting on it.

Each of those roles is a skill in my [mcstack](https://github.com/Adrianval96/mcstack) repository. Around them I built a context base, a set of notes the models can read without my prompting them. It keeps growing, so I am now building a RAG system to search it.

For the past few months the development itself has been mostly automated. I found that spec-driven development, on a solid base of methods and rules, beats writing the code by hand. I learned this through trial and error, and it taught me how AI can be used well.

## Now

Today I consider myself a product engineer with a good understanding of AI workflows. I am starting to build automated workflows on the Claude API, from simple Telegram bots to business automations, and I plan to keep expanding what I know.

I am ambitious, and I want to work with people who see the value of having someone like me on their team. I bring product knowledge, enterprise-level technical experience and ambition.
