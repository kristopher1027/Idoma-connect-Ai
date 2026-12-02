# IdomaConnect AI

**Ai wa — Idoma culture, language, and heritage, in our own voice.**

IdomaConnect AI is a cultural knowledge and discovery project focused on making Idoma language, stories, places, festivals, and community knowledge easier to explore. Its goal is to help people learn about Idoma heritage through a connected digital experience rather than disconnected pages and scattered information.

> **Project status:** Active development. The repository contains a working web application structure and feature routes. Individual features and integrations may still be evolving; this README does not claim that every route or AI workflow is production-ready.

## What the project explores

The application navigation includes these public-facing areas:

- **Assistant** — a conversational entry point for exploring Idoma-related questions.
- **Knowledge** — a place to browse the project's cultural knowledge collection.
- **Language** — language-learning experience for Idoma.
- **Translate** — English and Idoma translation experience.
- **Stories** — cultural stories and folktales.
- **Places** — exploration of places connected to Idoma heritage.
- **Festivals** — information about festivals and cultural events.
- **Businesses** — a directory of local businesses.
- **Admin** — authenticated management of the content library.

The project roadmap also records work on verifying cultural places, festivals, and local businesses with credible sources, replacing knowledge entries with source-backed records, and checking that the assistant retrieves and cites that knowledge correctly.

## Why it matters

Language and cultural knowledge are easier to lose when they are difficult to find, fragmented, or described without context from the communities they represent. IdomaConnect AI explores how software can support cultural discovery while keeping source quality and respectful representation central to the experience.

The project is intended as a learning and development effort, not as an authoritative substitute for community knowledge holders or primary sources. Cultural facts should be reviewed and attributed carefully.

## Technology

| Area | Technology |
| --- | --- |
| Application | React 19 and TypeScript |
| Routing and server framework | TanStack Router and TanStack Start |
| Build tooling | Vite |
| Styling | Tailwind CSS 4 |
| UI components | Radix UI-based components and Lucide icons |
| Data and authentication integration | Supabase |
| Database tooling | Drizzle ORM and Drizzle Kit |
| Validation and forms | Zod and React Hook Form |
| Testing / quality scripts | ESLint and Prettier |

Exact package versions are maintained in `package.json` and the lockfile.

## Application structure

The main application routes are in `src/routes/`. Supabase client and authentication integration code is in `src/integrations/supabase/`. Database-related configuration and migrations are maintained in the repository's Drizzle and Supabase directories.

The application uses TanStack Start with a custom server entry and a shared root layout. The root layout provides the site navigation, page shell, authentication-aware admin link, metadata, and error handling.

## Run locally

### Requirements

- Node.js compatible with the versions used by the project dependencies
- npm
- Access to a Supabase project configured for the application

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create a local `.env` file and provide the Supabase project configuration expected by the application. The current client integration uses the following public configuration names:

```dotenv
SUPABASE_PROJECT_ID=your-project-id
SUPABASE_PUBLISHABLE_KEY=your-publishable-key
SUPABASE_URL=https://your-project.supabase.co

VITE_SUPABASE_PROJECT_ID=your-project-id
VITE_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
VITE_SUPABASE_URL=https://your-project.supabase.co
```

Use your own project's values. Do not commit private service-role keys, database passwords, access tokens, or other secrets. Keep local environment files out of version control.

### Start the development server

```bash
npm run dev
```

### Build and check code quality

```bash
npm run build
npm run lint
```

A successful build and lint run should be verified against the current default branch before describing a release as production-ready.

## Cultural data and source quality

The project roadmap records a deliberate data-quality workflow:

1. Research Idoma places, festivals, and local businesses using credible sources.
2. Replace draft knowledge entries with factual, source-backed records.
3. Keep public directory information consistent with the verified records.
4. Check that assistant responses retrieve the updated knowledge and cite the relevant sources.

This is an ongoing responsibility. Where sources disagree or evidence is limited, the application should communicate uncertainty rather than present an unsupported claim as fact.

## Roadmap

The next areas of improvement include:

- Continue expanding and reviewing the source-backed Idoma knowledge collection.
- Improve language-learning and translation experiences with community-informed content.
- Strengthen citations and source visibility in assistant responses.
- Improve content review and administration workflows.
- Expand accessibility, mobile usability, automated testing, and deployment documentation.

## Author

**Christopher Okoh**

- [GitHub](https://github.com/kristopher1027)
- [LinkedIn](https://www.linkedin.com/in/christopher-okoh-391933430/)
- [Portfolio](https://christopher-okoh.vercel.app/)
- [Email](mailto:xtopher1027@gmail.com)

---

*Built to make cultural knowledge easier to discover, learn, and preserve.*
