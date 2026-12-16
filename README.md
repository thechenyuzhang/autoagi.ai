# AutoAGI.ai • Product concept site

A small Next.js site introduces an autonomous-agent product concept and collects interest through linked forms. This repository contains the original public-facing page.

## How it works

[The page](src/app/page.tsx) defines the headline, cards and external links. [The layout](src/app/layout.tsx) sets navigation metadata and typography. [The hello route](src/app/api/hello/route.ts) is a starter API example.

Start the development server, open the root page and tab through the interest cards. Verify focus order and link destinations without submitting a form. The Google font may require network access during setup.

## Local setup

```sh
npm ci && npm run dev
```

## What you can inspect

The available artifact is a landing page. An agent planner, execution environment and task-performance results are outside this checkout.

Local verification covered syntax in 6 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.
