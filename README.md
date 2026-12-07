# Voxley Dimension — 3D & AR Product Viewer

**Let customers see it before they order it: QR-code-to-AR product previews for restaurants, fashion and retail — no app required.**

> 🔒 **Source code is private.** This repository is a showcase of the project.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![model-viewer](https://img.shields.io/badge/%3Cmodel--viewer%3E-WebXR%20%2F%20AR-4285F4?logo=google&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Storage%20%2B%20Postgres-3FCF8E?logo=supabase&logoColor=white)
![QR](https://img.shields.io/badge/QR-qrcode.react-000000)

![Voxley Dimension landing page](screenshots/01-hero.jpg)

## Overview

Voxley Dimension is a product concept for local businesses in Pakistan (Lahore & Karachi): a dish, garment or product is 3D-scanned, and the business gets a QR code to print on a menu card, table tent, mirror tag or packaging. A customer scans the code with their phone camera and the 3D model opens straight in the mobile browser — rotate, zoom, or tap **"View in your space"** to place it life-size on their table or floor with augmented reality.

The project has two parts:

1. **Voxley Dimension demo site** — a sales / landing page with a live, interactive 3D + AR showroom, QR generator and pilot-booking flow.
2. **Dimension AR (prototype platform)** — a full-stack MVP: an asset dashboard where `.glb` models are uploaded, stored in Supabase and turned into shareable AR viewer links and QR codes, plus a mobile-first WebXR viewer page.

## Key features

### Landing page & live demo
- **Interactive 3D showroom** built on Google's `<model-viewer>` web component — orbit, zoom, auto-rotate, shadows, with AR via WebXR, Scene Viewer (Android) and Quick Look (iOS, USDZ).
- **Four demo categories** — Restaurant & Cafe, Fashion & Apparel, Furniture & Decor, Electronics & Gadgets — each with a spec panel (polygon count, real-world dimensions, object ID, device support).
- **Lighting environments** — Neutral, Dark, Cyberpunk and Studio presets that restyle the viewer stage.
- **QR code simulator** — generates a scannable QR card per product ("Table Menu QR", "Mirror Tag QR", …) with step-by-step instructions for the in-store flow.
- **Pilot booking modal** — lead form with business details and a success state.
- Sections for before/after comparison (flat photo vs. 3D scan), a three-step "how it works", benefits and pricing packages; bilingual Roman-Urdu / English copy aimed at the local market; fully responsive.

### Dimension AR platform (MVP)
- **Asset dashboard** — drag-and-drop `.glb` upload with validation and status feedback, an asset library with an auto-generated QR code per model, *copy embed code* (iframe snippet), *inspect 3D model* and delete actions.
- **Express REST API** — `POST /api/upload` (Multer, in-memory), `GET /api/products`, `DELETE /api/products/:id`, plus health/DB check routes.
- **Supabase** — models are stored in a Supabase Storage bucket; product records (name, public model URL, timestamp) are stored in Postgres; deleting a product removes both.
- **Mobile AR viewer** (`/view?model=…`) — loading progress overlay, WebXR session handling, floor/table placement at fixed real-world scale, and a custom "View in your space" AR button.

## Tech stack

| Layer | Tools |
| --- | --- |
| Front end | React 19, Vite, React Router, lucide-react icons |
| 3D / AR | `@google/model-viewer` (WebXR, Scene Viewer, Quick Look), glTF/GLB + USDZ models |
| QR | `qrcode.react` (dashboard), QR image generation in the demo |
| Back end | Node.js, Express, Multer, CORS, dotenv |
| Data & storage | Supabase (Postgres + Storage) |

## Screenshots

### Landing page and live demo

| | |
| --- | --- |
| ![Hero](screenshots/01-hero.jpg) | ![Live demo - apparel](screenshots/02-live-demo-apparel.jpg) |
| **Hero** — live 3D model in a scanner-style frame | **Live demo** — Fashion & Apparel model with spec panel |
| ![Live demo - cyberpunk lighting](screenshots/03-live-demo-cyberpunk-lighting.jpg) | ![QR generator](screenshots/04-qr-generator.jpg) |
| **Lighting presets** — Electronics model under the Cyberpunk environment | **QR simulator** — scannable QR card for a product |
| ![How it works](screenshots/05-how-it-works.jpg) | ![Pricing](screenshots/06-pricing.jpg) |
| **How it works** — scan, get QR codes, customer views in AR | **Pricing & packages** |

### Dimension AR platform

![Dimension AR dashboard](screenshots/07-dimension-dashboard.jpg)
*Asset dashboard — upload zone and model library with per-model QR codes (shown here with sample entries; the API was mocked for the screenshot).*

<p align="center">
  <img src="screenshots/08-mobile-landing.jpg" alt="Mobile landing page" width="280" />
  &nbsp;&nbsp;
  <img src="screenshots/09-mobile-ar-viewer.jpg" alt="Mobile AR viewer" width="280" />
  <br /><em>Mobile landing page (left) and the mobile WebXR viewer page (right)</em>
</p>

## How it works

```
 Business uploads .glb ──► Express API ──► Supabase Storage (model file)
                                     └──► Supabase Postgres (product record)
                                              │
 Dashboard lists products ◄───────────────────┘
   └─ generates QR + embed code for  /view?model=<file>
                                              │
 Customer scans QR ──► mobile browser ──► <model-viewer> ──► "View in your space" (WebXR AR)
```

- The demo site is a single React component that lazy-loads `<model-viewer>` from a CDN and drives it with React state (active model, environment, modals).
- The platform client and server run together with `concurrently` in development; the viewer page reads the model file name from the query string and builds the public Supabase Storage URL.

## Status

🧪 Working prototype / sales demo. The landing page is built for production (`vite build`); the Dimension AR platform is an MVP. The demo showroom uses public sample models from the `<model-viewer>` project, and the testimonials, client names and impact figures on the landing page are illustrative marketing copy, not real customer data.
