# Alalfy Blog - Front End

> [!NOTE]
> This is an older project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

An Arabic, right-to-left blog front end built with React and TypeScript. It reads posts and categories from a separate REST API (a Laravel blog backend) and also lists recent articles from the author's Medium feed.

## Tech stack
- React 18 with TypeScript, built with Vite 5
- React Router 6 for client-side routing
- Tailwind CSS 3 with shadcn/ui (Radix UI) components
- DOMPurify for sanitizing post HTML, react-syntax-highlighter for code blocks

## Features
- Home page with hero posts, featured posts, latest posts and posts grouped by category
- Post page (`/post/:slug`) that renders the post body as sanitized HTML with styled code blocks
- Category page (`/category/:slug`) listing the posts of one category
- Header and footer category menus loaded from the API
- Recent Medium articles pulled from the RSS feed and shown as cards
- Light and dark theme toggle, saved in the browser
- A "hire me" section that links to the author's contact channels
- Loading and error states while data is fetched

## Getting started
```sh
npm install
npm run dev
```
The API base URL is set in `src/lib/api.ts`.
