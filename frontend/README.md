# SteamSelfGifter Frontend

The web interface of SteamSelfGifter: a React, TypeScript and Vite application
that talks to the backend over `/api` and `/ws`. It needs Node 26 (`.nvmrc`).

To run it, test it and build it, see
[Run SteamSelfGifter from source](../docs/how-to/run-from-source.md) and
[Run the tests](../docs/how-to/run-the-tests.md).

## Tech Stack

- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **TanStack Query** - Data fetching and caching
- **React Router** - Client-side routing
- **Zustand** - Client-only state
- **Recharts** - Charts

## Directory Structure

```
frontend/
├── src/
│   ├── components/        # UI components
│   │   ├── common/       # Buttons, cards, inputs, etc.
│   │   ├── features/     # Components of one feature
│   │   ├── analytics/    # Charts
│   │   ├── layout/       # Page frame and navigation
│   │   └── providers/    # WebSocket provider
│   ├── hooks/            # TanStack Query hooks for the API
│   ├── pages/            # Page components
│   ├── services/         # API client, WebSocket client
│   ├── stores/           # Zustand stores (giveaway filters, theme, UI)
│   ├── types/            # TypeScript definitions
│   ├── utils/            # Helpers
│   ├── App.tsx           # Main app with routing
│   └── main.tsx          # Entry point
├── e2e/                  # Playwright specs
└── package.json          # Dependencies and scripts
```

## Pages

| Page | Path | Shows |
|---|---|---|
| Dashboard | `/dashboard` | Session status, scheduler controls, points, active giveaways, today's entries, win rate and the entered giveaways |
| Giveaways | `/giveaways`, `/giveaways/wishlist`, `/giveaways/dlc`, `/giveaways/entered` | Giveaways to browse, filter and enter |
| Wins | `/wins` | Giveaways won |
| History | `/history` | Entry history |
| Analytics | `/analytics` | Statistics and trends |
| Settings | `/settings` | Session and auto-join configuration |
| Logs | `/logs` | Activity logs |

## Architecture

### Data Flow

```
Pages → Hooks (useGiveaways, etc.) → API client → Backend
                ↓
         TanStack Query cache
```

### Key Hooks

- `useGiveaways` / `useInfiniteGiveaways` - Giveaway data
- `useSettings` / `useUpdateSettings` - App settings
- `useSchedulerControl` - Start, stop, pause and resume the scheduler; trigger a scan, a processing pass, a win sync or a full cycle
- `useWebSocketEvent` / `useWebSocketQueryInvalidation` - Real-time updates

### State Management

- **Server state**: TanStack Query (caching, refetching)
- **Client state**: Zustand (giveaway filters, theme, UI)
- **URL state**: React Router
