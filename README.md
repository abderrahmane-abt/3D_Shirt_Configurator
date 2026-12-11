<div align="center">
  <img src="./public/logo.png" alt="3D Apparel Configurator Logo" width="112" />
  <h1>3D Apparel Configurator</h1>
  <p><strong>Real-Time Interactive 3D Product Customization Platform Built with React, Three.js, and Tailwind CSS v4</strong></p>

  <p>
    <strong>English</strong> ·
    <a href="./README.ar.md">العربية</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS v4" />
  </p>
</div>

---

## Overview

**3D Apparel Configurator** is a browser-based interactive 3D customization tool powered by **React Three Fiber** and **Three.js**. Users can inspect studio-lit GLB apparel models in real time with smooth orbit controls, switch products instantaneously, customize individual garment regions with presets or an RGB color picker, and upload custom PNG/SVG decals onto the Polo Shirt with fine-grained 3D transform controls.

---

## Key Features

- **Multi-Product 3D Showcase:** Switch seamlessly between three preloaded GLB apparel models:
  - **Polo Shirt** (`ShirtFixed.glb`) — Body, Collar, Trims, Buttons, and Custom Logo Decal
  - **Cap** (`cap2.glb`) — Body Color Customization
  - **Shorts** (`shortSYOUR.glb`) — Body Color Customization
- **Dynamic Color & Background Controls:** Curated color swatches plus a full RGB color picker for each garment zone and live canvas background color adjustment.
- **Custom Logo Decal Projection:** Upload transparent PNG or SVG logos (validated for minimum `1000x1000` resolution) and interactively tune `Position (X, Y, Z)`, `Scale`, and `Rotation` on the 3D Polo Shirt.
- **Studio Lighting & Orbit Camera:** Built with `@react-three/drei` `Stage` environment lighting, real-time loading progress indicator, and constrained `OrbitControls`.

---

## Project Structure

```text
3D_Shirt_Configurator/
├── public/
│   ├── logo.png              # Brand logo & favicon
│   ├── ShirtFixed.glb        # 3D Polo Shirt model
│   ├── cap2.glb              # 3D Cap model
│   └── shortSYOUR.glb        # 3D Shorts model
├── src/
│   ├── components/
│   │   ├── PoloShirt.jsx     # Polo Shirt 3D mesh, material bindings & decal projection
│   │   ├── Cap.jsx           # Cap 3D mesh & material bindings
│   │   └── Shorts.jsx        # Shorts 3D mesh & material bindings
│   ├── App.jsx               # Main 3D Canvas, scene controls, and sidebar UI
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── eslint.config.js
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- npm 9+

### Installation & Development Server

```bash
git clone https://github.com/abderrahmane-abt/3D_Shirt_Configurator.git
cd 3D_Shirt_Configurator
npm install
npm run dev
```

### Production Build

```bash
npm run build
npm run preview
```

---

## Tech Stack

- **UI Framework:** React 19 + Vite
- **3D Rendering:** Three.js, `@react-three/fiber`, `@react-three/drei`
- **Styling:** Tailwind CSS v4
- **Linting:** ESLint
