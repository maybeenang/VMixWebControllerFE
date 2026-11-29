# VMixWebControllerFE

Frontend for the **vMix web controller**, a React + TypeScript + Vite app that talks to the VMixWebControllerBE backend over Socket.IO.

## Features

- Drag and drop control surface (`src/components/Draggable.tsx`, `Dropable.tsx`)
- Hero/item selection components (`SelectHero.tsx`, `SelectItem.tsx`)
- Tailwind-based styling

## Tech Stack

- React + TypeScript + Vite
- Tailwind CSS
- shadcn-style component setup (`components.json`)

## Installation

```bash
pnpm install
cp .env.example .env   # configure backend URL
```

## Running

```bash
pnpm dev        # dev server
pnpm build      # production build
pnpm preview    # preview build
```

## Project Structure

```
├── src/
│   ├── App.tsx
│   ├── components/       # Draggable, Dropable, SelectHero, SelectItem, ...
│   └── ...
├── components.json       # shadcn config
├── index.html
└── package.json
```

## License

No license declared.
