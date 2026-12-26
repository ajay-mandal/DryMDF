# DryMDF

Open-source, offline Markdown editor and PDF exporter for Apple Silicon Macs.

Write Markdown with a live preview, organize documents into workspaces, set up the page, and export to PDF, HTML, or Markdown. Editing, preview, and export run on your Mac. AI-assisted editing is optional and uses the provider you connect.

## Download

Get the latest `DryMDF-<version>-arm64.dmg` from [Releases](https://github.com/ajay-mandal/DryMDF/releases). DryMDF needs an Apple Silicon Mac with macOS 13 or later.

1. Open the disk image and drag **DryMDF** into **Applications**.
2. Launch DryMDF from Applications. The app is ad-hoc signed and unnotarized. If macOS blocks it on first launch, follow [Apple’s Open Anyway instructions](https://support.apple.com/en-us/102445).

To check the download, save the DMG and its `.sha256` file in the same folder and run:

```sh
shasum -a 256 -c DryMDF-<version>-arm64.dmg.sha256
```

## Features

- Markdown editor (CodeMirror 6) with a live preview of GitHub Flavored Markdown, Mermaid diagrams, KaTeX math, and code highlighting
- Workspaces for local Markdown files, session restore, and a recovery prompt when a file changes or goes missing on disk
- PDF page setup (paper size, orientation, margins) with an on-demand PDF preview
- Export to PDF, HTML, or Markdown through macOS sheets
- Optional AI-assisted editing: fix spelling and grammar, improve style, or rewrite the selected text with your own instructions
- AI providers: Ollama, LM Studio, an OpenAI-compatible API key, or Sign in with ChatGPT
- Light and dark appearance

See the [changelog](./CHANGELOG.md) for what changed in each release.

## Project structure

```
DryMDF/
├── apps/
│   ├── desktop/      # Electron shell for the macOS app
│   ├── frontend/     # Next.js editor, preview, and export UI
│   └── backend/      # NestJS API for the web version (PDF jobs, queues, WebSocket progress)
├── packages/
│   └── shared/       # Shared types and constants
├── docs/             # Project, API, and release documentation
└── docker/           # Container configuration
```

The desktop app bundles the static frontend build and renders PDFs locally. The NestJS backend is only used by the web version.

## Development

### Prerequisites

- Node.js 22.12 or newer for the desktop app (Node.js 20.9 or newer for the web version)
- pnpm 8.15.4
- Docker, to run Redis for the web version

Run commands from the repository root after `pnpm install`.

### Desktop app

```bash
# Build the frontend and open the app
pnpm --filter @drymdf/desktop start

# Package an Apple Silicon DMG into apps/desktop/out/make
pnpm --filter @drymdf/desktop make
```

### Web version

```bash
cp apps/frontend/.env.example apps/frontend/.env.local
cp apps/backend/.env.example apps/backend/.env

# Start Redis on port 6380
docker compose up -d redis

# Start the frontend and API
pnpm dev
```

This starts the frontend at http://localhost:3000 and the API at http://localhost:4000, with API documentation at http://localhost:4000/api/docs.

### Checks

```bash
pnpm lint          # ESLint (can rewrite backend files)
pnpm type-check    # TypeScript
pnpm test          # Backend unit tests
pnpm format:check  # Prettier
```

## Documentation

- [Development guide](./docs/DEVELOPMENT.md)
- [Desktop CI and release guide](./docs/DESKTOP_CI.md)
- [Desktop migration plan](./docs/DESKTOP_MIGRATION_PLAN.md)
- [Project plan](./docs/PROJECT_PLAN.md)
- [API documentation](./docs/API.md)

## Contributing

Contributions are welcome. Please read the [contributing guidelines](./CONTRIBUTING.md) first.

## License

MIT © Ajay Mandal
