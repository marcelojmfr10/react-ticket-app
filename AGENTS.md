# AGENTS.md — 04-ticket-app

Cliente React de sistema de turnos en tiempo real.

## Stack

- Bun
- React 19.2.0
- Vite 7.2.4
- TypeScript 5.9.3
- Tailwind CSS 4.1.18
- React Router 7.11.0

## Comandos

Gestor de paquetes: `bun`.

| Comando | Ejecuta |
|---|---|
| `bun run dev` | `vite` |
| `bun run build` | `tsc -b && vite build` |
| `bun run lint` | `eslint .` |
| `bun run preview` | `vite preview` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/pages/` | Welcome, Kiosk, DeskSelect, Desk, Board |
| `src/context/ · src/hooks/` | WebSocket y `useSocketTicket` |
| `src/components/ · src/layouts/` | UI, clima, YouTube |
| `src/utils/ · src/types/` | Formato y tipos |

## Arquitectura

- Estado de la cola recibido por WebSocket; rutas con React Router.
- Clima con Open-Meteo.

## Convenciones

- Tailwind 4.

## Precauciones

- Requiere `Bun-Servers/04-ticket-app` (`ws://localhost:3200`).
- Variables de entorno: `VITE_WEATHER_LAT`, `VITE_WEATHER_LON`, `VITE_WEATHER_LABEL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
