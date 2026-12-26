# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial project setup with Turborepo monorepo
- NestJS backend with PDF generation via Puppeteer
- Bull queue system with Redis for async job processing
- WebSocket support for real-time job progress updates
- Swagger/OpenAPI documentation
- Health check endpoints
- Markdown parsing with unified ecosystem
- Mermaid diagram support (server-side rendering)
- PDF customization options (margins, page size, headers/footers)
- HTML export functionality
- Shared types and constants package
- Rate limiting with @nestjs/throttler
- Redis caching support

## [0.1.1] - 2026-12-26

### Added

- AI-assisted Markdown editing in the desktop app: fix spelling and grammar, improve style, or rewrite the selected text with your own instructions. Recent requests are kept in a chat history.
- AI provider settings for Ollama, LM Studio, OpenAI-compatible API keys, and Sign in with ChatGPT, with a connection test and a masked preview of saved keys.
- PDF page setup (paper size, orientation, margins) with an on-demand PDF preview.
- macOS export sheets, and a recovery prompt when a workspace file changes or goes missing on disk: keep the draft, reload the file, or locate it.
- Versioned Apple Silicon installer filenames (`DryMDF-<version>-arm64.dmg`).

### Fixed

- Mermaid diagrams rendered blank in the Markdown preview (#9).

### Removed

- Cloud Run backend deployment workflows.

[Unreleased]: https://github.com/ajay-mandal/DryMDF/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/ajay-mandal/DryMDF/compare/v0.1.0...v0.1.1
