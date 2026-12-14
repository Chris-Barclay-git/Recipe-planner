# Recipe Planner

A weekly meal planner built as a team project at Dev Academy Aotearoa (November 2026). You can save recipes, edit or delete them, and plan which meal you're having on each day of the week.

This is my copy of the team repo, [Koanga-2026/Recipe-planner](https://github.com/Koanga-2026/Recipe-planner). All the branches are kept, so you can see how we split the work into tickets.

## What it does

- Lists your saved recipes, with a details page for each one
- Add, edit and delete recipes
- Plan recipes by day and meal type for the week
- Log in and out with Auth0

## Stack

React, TypeScript, TanStack Query, React Router, Node.js, Express, Knex.js, SQLite (locally) and PostgreSQL, Auth0, Vitest

## Run it locally

```sh
npm install
npm run knex migrate:latest
npm run knex seed:run
npm run dev
```

## What I learned

Working on our own branches and merging through tickets, and setting up a Knex database with a foreign key between recipes and the weekly plan.
