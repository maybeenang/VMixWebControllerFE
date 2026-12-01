# VMixWebControllerFE

Web operator panel built specifically to control **vMix** live broadcast overlays for **Mobile Legends: Bang Bang (MLBB)** esports tournaments. Created while working as an Esports Tournament Organizer & Broadcast Graphic Artist so operators can manage draft pick/ban, match scoreboards, waiting tickers, MVP highlights, and post-match result graphics from a browser via `VMixWebControllerBE` (Socket.IO).

## Features

- **Broadcast Tabs**: Dedicated control views for `Waiting`, `General`, `Draft`, `In Game`, `MVP`, `Result`, and `Pengaturan` (`src/components/tabs/`)
- **MLBB Draft Pick & Ban**: Searchable hero pick/ban selectors (`SelectHero.tsx`) paired with drag-and-drop player ordering (`@dnd-kit`) and draft countdown display
- **In-Game & Match Overlays**: Live score updates, running ticker text, turtle/objective states, battle spell/emblem/item pickers, and post-match MVP/result triggers
- **Team & Roster Management**: Live-synced tournament team and player tables persisted through the Socket.IO backend (`PengaturanTab.tsx`, `TambahTeamDialog.tsx`)

## Tech Stack

- React + TypeScript + Vite
- Tailwind CSS + Radix UI (`shadcn`-style components) + `@dnd-kit` + `@tanstack/react-table`
- Socket.IO Client + `node-vmix` command types

## Installation

```bash
pnpm install
cp .env.example .env   # configure backend Socket.IO URL and vMix GTZIP input names/asset paths
```

## Running

```bash
pnpm dev        # dev server
pnpm build      # production build
pnpm preview    # preview build
```

## Project Structure

```text
├── src/
│   ├── App.tsx
│   ├── components/
│   │   ├── tabs/         # Waiting, General, Draft, InGame, MVP, Result, Pengaturan
│   │   ├── dialogs/      # Team creation dialog
│   │   └── ui/           # Reusable UI primitives
│   ├── hooks/            # Team, hero, item, spell, score, and socket state hooks
│   ├── lib/commands/     # vMix SetText / SetImage command builders
│   └── providers/        # BlueTeam and RedTeam context providers
├── .env.example
├── index.html
└── package.json
```

## License

No license declared.
