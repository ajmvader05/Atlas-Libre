# Atlas Liber (Windows-only Tauri Scaffold)

This repository provides a Windows-only Tauri + React + TypeScript + TailwindCSS scaffold for the **Atlas Liber** desktop application.

## Folder structure

```
.
├── index.html
├── package.json
├── postcss.config.cjs
├── tailwind.config.cjs
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
├── src
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
└── src-tauri
    ├── Cargo.toml
    ├── build.rs
    ├── tauri.conf.json
    └── src
        └── main.rs
```

## Requirements

- **Windows 10/11** with the Rust toolchain installed (Rust + Cargo)
- **Node.js 18+** with npm
- **Visual Studio Build Tools** for Windows (C++ build tools) as required by Tauri

## Setup

```bash
npm install
```

## Development

```bash
npm run dev
```

This starts the Vite dev server and launches the Tauri app.

## Build

```bash
npm run build
```

This builds the frontend and produces Windows installers (MSI/NSIS) via Tauri.

## Scripts

- `npm run dev`: Run Tauri in dev mode.
- `npm run dev:frontend`: Run Vite only.
- `npm run build`: Build the Windows installers.
- `npm run build:frontend`: Build the Vite frontend.
- `npm run preview`: Preview the built frontend.
- `npm run lint`: Run ESLint.
- `npm run format`: Run Prettier.

## Notes

- This is a scaffold only; no app features are implemented yet.
- The Tauri bundle targets are set to Windows (`msi`, `nsis`).
