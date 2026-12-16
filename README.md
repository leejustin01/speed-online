# Speed Online

A real-time multiplayer version of **Speed**, the fast-paced two-player card game. Race against your opponent to play cards, clear your hand, and claim victory. Built with React, TypeScript, Node.js, and Socket.IO.

## Features

- **Real-Time Multiplayer:** Play against other players with live game-state synchronization powered by Socket.IO.
- **Server-Authoritative Architecture:** Centralized game logic ensures consistent state across clients and prevents client-side manipulation.
- **Deterministic Game Engine:** Immutable game-state reducer handles card movements, validates actions, and enforces game rules.
- **Interactive Gameplay:** Drag-and-drop card interactions with keyboard shortcuts for faster play.
- **Low-Latency Communication:** Event-driven client-server architecture for responsive gameplay.
- **Input Validation:** Server-side validation prevents invalid moves and unauthorized state changes.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Backend | Node.js |
| Real-Time Communication | Socket.IO |
| UI Interactions | React DnD |
| Development | Git, npm |

## Architecture

Speed Online uses a client-server architecture with an authoritative game server.

1. **Client:** React renders the game interface and captures player interactions.
2. **Communication:** Socket.IO handles real-time communication between players and the server.
3. **Game Engine:** A deterministic, immutable reducer processes player actions and transitions the game state.
4. **Validation:** The server validates player actions against the current game state before broadcasting updates.
5. **Synchronization:** Updated game states are distributed to connected players to maintain a consistent gameplay experience.

## Controls

| Input | Action |
|---|---|
| Drag and Drop | Play cards |
| Keys 1–5 | Keyboard-based card selection |
| R | Draw a card |

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd speed-online
