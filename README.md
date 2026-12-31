# Indoor Store Navigation

Indoor guidance for shops. A shopper scans a QR code, searches for a product and follows the route to the right shelf, with no app to install.

> This repository presents the project. The product is in production, so its name and source code stay private. I am happy to walk through it in an interview.

| Shopper view | Floor plan editor |
|---|---|
| ![Shopper view](images/store.png) | ![Floor plan editor](images/editor.png) |

The store and its products are fictional.

## How the route is calculated

1. **Graph generation.** A grid of points is laid over the floor plan. Points inside walls or shelves are removed, and the others are linked to their eight neighbours when nothing is in the way.
2. **Shortest path.** A* finds the route to one product, across floors if needed. A reduced mobility option avoids stairs.
3. **Shopping list.** Dijkstra builds the distance matrix between products. A nearest-neighbour order is then improved with 2-opt.
4. **Smoothing.** Line-of-sight shortcuts straighten the path.
5. **Instructions.** The path becomes step-by-step directions that use store areas as landmarks.

```mermaid
flowchart LR
  P[Floor plan] --> G[Walkable graph]
  QR[QR code: starting point] --> R
  L[Product or shopping list] --> R[Route planner]
  G --> R
  R --> O[Stop order: Dijkstra and 2-opt]
  O --> A[A* path]
  A --> S[Smoothing]
  S --> I[Directions and map]
```

## Technical choices

- **Known limits are stated.** A QR code gives a starting point, not live tracking, and the interface says so.
- **Positioning sits behind one interface,** so Bluetooth or UWB beacons could be added without changing the route planner.
- **Public API** with keys and an OpenAPI description for products and stores.
- **Catalogue import** from CSV and Excel.

**Stack:** Next.js 16, TypeScript, Tailwind CSS 4, Drizzle ORM, Neon PostgreSQL, Vercel

## Author

Wilkens Galan, AI Product Engineer. [GitHub](https://github.com/WILKENS05) | [LinkedIn](https://www.linkedin.com/in/wilkens-galan-290b49264/)
