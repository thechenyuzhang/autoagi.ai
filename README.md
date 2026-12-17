# AutoAGI.ai · Which task would you delegate?

In 2023 I was exploring how an assistant might plan a task, act on it and recover when an action failed. Before choosing tools, I wanted to narrow the question to what a visitor would actually hand over. This repository preserves the Next.js concept page for that idea.

## Three entry points, one form

[The homepage](src/app/page.tsx) gives visitors three choices. Here is how I would use those labels in a design interview.

| Card | Example task | Where would a person want control? |
|---|---|---|
| AI+Education | Assemble a week of practice | Approve the learning goal before scheduling |
| AI+PAAS | Prepare an application environment | Review permissions before changing resources |
| AI+Q&A | Resolve a question from conflicting sources | Inspect the disagreement before accepting an answer |

All three cards link to the **same form URL**. This keeps the page simple, but the URL loses which card the visitor chose. Preserving that choice would make it possible to compare the tasks visitors describe across audiences.

Planning, execution and recovery remain design questions. The [sample API route](src/app/api/hello/route.ts) serves a starter example. The repository contains no agent performance results.

<details>
<summary>Inspect the Next.js page</summary>

```sh
npm ci && npm run dev
```

Open `/` and tab through the three cards. Compare each link destination without submitting the external form. [The layout](src/app/layout.tsx) defines metadata and typography. The Google font may require network access during setup.

</details>
