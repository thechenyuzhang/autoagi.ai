# AutoAGI.ai · Product concept site

A small Next.js site introduces an autonomous-agent product concept and collects interest through linked forms. This repository contains the original public-facing page.

## Three audiences, one destination

The homepage offers **AI+Education**, **AI+PAAS** and **AI+Q&A**. A visitor might arrive looking for help learning a subject, infrastructure for an application or answers to a question. Comparing these cards makes one design choice visible. The three links point to the same form.

That makes this a useful example of a concept test. If the goal were to learn which idea drew someone in, the form or the navigation would need to preserve that choice. Counting all responses together would lose it.

## Implementation

[The page](src/app/page.tsx) defines the headline, cards and external links. [The layout](src/app/layout.tsx) sets navigation metadata and typography. [The hello route](src/app/api/hello/route.ts) is a starter API example.

Start the development server, open the root page and tab through the interest cards. Verify focus order and link destinations without submitting a form. The Google font may require network access during setup.

## Run locally

```sh
npm ci && npm run dev
```

## Prototype scope

The available artifact is a landing page. An agent planner, execution environment and task-performance results are outside this checkout.

When revisiting this page, start by checking whether the card labels make the three intended uses distinguishable. A screen capture and a short explanation of each destination would be a more useful milestone than adding another category.
