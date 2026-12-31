# CRM dashboard

A private dashboard a small team uses to keep track of clients, leads, projects, to-dos, subscriptions and accounts.

The source code is private. This page describes how it works.

![Home page with the morning brief](screenshots/home.png)

All names and figures in the screenshots are made up.

## How it works

There is no database. The data is a set of Markdown and CSV files in a private GitHub repository. The dashboard reads and writes them through the GitHub API, so every change is a commit and there is a full history of who changed what.

```mermaid
flowchart LR
    A["Team member signs in"] --> B["Dashboard"]
    B -- reads --> C[("Private GitHub repository<br>Markdown and CSV files")]
    B -- "each edit is a commit" --> C
```

The home page shows a morning brief put together by fixed rules. It does not use AI.

![Projects](screenshots/projects.png)

![Leads](screenshots/leads.png)

![Accounts](screenshots/accounts.png)

## Built with

Next.js 16, React 19, TypeScript and Tailwind CSS 4. Sign-in uses a bcrypt password hash and a signed session cookie, with a lockout after repeated failed tries.

## How far it has been tested

It is deployed behind a login. It does not have automated tests yet.

[Back to my profile](https://github.com/MohammadSameerKhan)
