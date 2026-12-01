# Card Collection FS

A TypeScript monorepo currently set up with Turborepo and pnpm. The repository name suggests a full-stack card-collection application, but the current checked-in implementation is still an early scaffold: it contains two Next.js applications, shared workspace packages, and a small server-side user-list integration. A card collection domain or complete API is not implemented in the source reviewed.

## Workspace Overview

| Workspace | Purpose | Current state |
| --- | --- | --- |
| \`apps/web\` | Main Next.js application | Fetches users from an external API and renders their names. |
| \`apps/docs\` | Secondary Next.js application | Retains the default Next.js/Turborepo starter page. |
| \`packages/ui\` | Shared React UI components | Contains a small reusable button component. |
| \`packages/types\` | Shared TypeScript types | Exports a \`User\` interface. |
| \`packages/eslint-config\` | Shared ESLint configuration | Workspace lint configuration. |
| \`packages/typescript-config\` | Shared TypeScript configuration | Base configurations for workspace apps and packages. |

## Technology Stack

- **TypeScript**
- **Next.js 16** and **React 19**
- **Turborepo 2** for monorepo task orchestration
- **pnpm workspaces** for package management
- **Tailwind CSS 4** in the web application
- **ESLint 9** and **Prettier** for code quality and formatting
- **NestJS 11** dependencies appear in the lockfile, but an API application source/package was not present in the current repository tree reviewed

## Current Implementation

### Web application

The \`apps/web\` home page is an asynchronous Server Component. It calls \`getUsers()\`, which requests data from the \`/user\` endpoint at \`process.env.API_URL\`, then renders the returned users' names.

The shared \`@repo/types\` package provides the \`User\` interface:

- \`id\`
- \`name\`
- \`email\`

The web app uses the shared \`@repo/ui/button\` component, although the current home page does not render that button.

### Docs application

The \`apps/docs\` application currently displays the standard Turborepo starter screen, including links to Turborepo and Vercel and a demonstration button.

### Shared UI package

The \`@repo/ui\` package currently contains a client-side button that displays a browser alert using the supplied app name.

## Getting Started

### Requirements

- Node.js 18 or newer
- pnpm 9

### Install dependencies

From the repository root:

\`\`\`bash
pnpm install
\`\`\`

### Run the workspace

\`\`\`bash
pnpm dev
\`\`\`

Turborepo runs the development tasks for the configured workspaces. The web app is configured for port \`3000\`; the docs app is configured for port \`3001\`.

### Build

\`\`\`bash
pnpm build
\`\`\`

### Quality checks

\`\`\`bash
pnpm lint
pnpm check-types
pnpm format
\`\`\`

The root scripts delegate build, lint, and type-check tasks through Turborepo. The format script runs Prettier across TypeScript, TSX, and Markdown files.

## Configuration

The web application expects an API base URL in the \`API_URL\` environment variable. The server-side request is made to:

\`\`\`text
\${API_URL}/user
\`\`\`

A compatible API providing that endpoint must be available for the web application's home page to load successfully. No environment example file or corresponding API implementation was identified in the current repository review.

## Repository Structure

\`\`\`text
apps/
├── docs/                 # Secondary Next.js starter application
└── web/                  # Next.js app with server-side user fetching
    ├── app/
    └── server/
        └── users.ts
packages/
├── eslint-config/        # Shared ESLint configuration
├── types/                # Shared TypeScript types
│   └── src/
│       └── users.type.ts
├── typescript-config/    # Shared TypeScript configurations
└── ui/                   # Shared React components
turbo.json                # Turborepo task pipeline
pnpm-workspace.yaml       # pnpm workspace definitions
package.json              # Root scripts and tooling
\`\`\`

## Current Scope and Limitations

- The repository does not currently implement card collection features such as cards, sets, collections, ownership, search, or collection management.
- The web application depends on an external \`API_URL/user\` endpoint. The API service source was not present in the current workspace review, so the endpoint's implementation and availability cannot be confirmed.
- The web page assumes the request succeeds and returns an array compatible with the \`User\` type; explicit HTTP status handling and error states are not implemented in the reviewed fetch helper.
- The docs application is still the default starter page.
- The shared UI package contains only a demonstration button.
- No automated test files were identified in the reviewed application and package sources.

## Project Focus

The current codebase is best described as a **Turborepo monorepo scaffold and early full-stack integration experiment**. It demonstrates workspace organization, shared TypeScript packages, shared UI components, task orchestration, and a Next.js Server Component fetching data from an external API. It should not yet be presented as a completed card-collection application.
