<<<<<<< HEAD
This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
=======
# AI Interview Copilot

## Day 1 Learning Notes

### Architecture Overview

text Browser    ↓ Next.js    ↓ React Component    ↓ JSX    ↓ HTML    ↓ User Interface 

---

## What is React?

React is a JavaScript library used to build user interfaces.

React applications are built using components.

Example:

tsx function Home() {   return <h1>Hello World</h1>; } 

A React component is simply a function that returns UI.

---

## What is JSX?

JSX stands for JavaScript XML.

Example:

tsx <h1>AI Interview Copilot</h1> 

Although it looks like HTML, it is JSX.

React converts JSX into browser-readable HTML.

Flow:

text JSX  ↓ React  ↓ HTML  ↓ Browser 

---

## What is a React Component?

Example:

tsx export default function Home() {   return (     <h1>AI Interview Copilot</h1>   ); } 

A React component is a JavaScript/TypeScript function that returns JSX.

Flow:

text Component  ↓ Returns JSX  ↓ React renders UI 

---

## Understanding export default

Example:

tsx export default function Home() 

export:
- Makes the component available to other files.

default:
- Marks it as the primary export of the file.

Home:
- Component name.

---

## What is Next.js?

Next.js is a React framework.

It provides:

- File-based routing
- Development server
- Hot reloading
- Image optimization
- Project structure
- Production build tools

Next.js simplifies React application development.

---

## How Next.js Works In This Project

File:

text app/page.tsx 

Automatically becomes:

text / 

or:

text http://localhost:3000 

No manual route configuration is required.

---

## Next.js Routing

Example:

text app/page.tsx 

↓

text / 

Homepage

Example:

text app/about/page.tsx 

↓

text / about 

Route generated automatically.

---

## What is npm?

npm = Node Package Manager

Used to install and manage dependencies.

Examples:

bash npm install npm run dev 

---

## What is Node.js?

Node.js is a JavaScript runtime.

It allows JavaScript to run outside the browser.

Next.js requires Node.js to run.

---

## What is npm run dev?

Command:

bash npm run dev 

Starts the Next.js development server.

Application becomes available at:

text http://localhost:3000 

---

## What is Hot Reloading?

When a file is saved:

text page.tsx 

Next.js automatically updates the browser.

No restart required.

---

## Tailwind CSS

Example:

tsx className="text-5xl font-bold" 

Meaning:

- text-5xl → large text
- font-bold → bold text
- mt-4 → margin-top

Tailwind styles components directly inside JSX.

---

## Current Flow

text User opens browser         ↓ localhost:3000         ↓ Next.js finds app/page.tsx         ↓ Runs Home()         ↓ Returns JSX         ↓ React converts JSX to HTML         ↓ Browser displays UI 

---

## Concepts Learned

- Node.js
- npm
- Next.js
- React
- JSX
- React Components
- export default
- Routing
- Tailwind CSS
- Development Server
- Hot Reloading
- GitHub Workflow

---

## Day 2 Goals

- Understand project structure
- Learn Props
- Learn Components
- Learn useState()
- Build Landing Page
- Create Navigation Bar
- Prepare for Authentication System
>>>>>>> 0168d13ddc15c1bdcf446037a04e098080491b8e
