🛒 Full-Stack E-Commerce Dashboard with Real-Time State Sync
A unified grocery delivery platform featuring seamless authentication, real-time cart management, dynamic inventory tracking, and an AI-driven smart basket — all in a single-page interface.

https://img.shields.io/badge/demo-live-success
https://img.shields.io/badge/JavaScript-ES6+-yellow
https://img.shields.io/badge/HTML5-E34F26
https://img.shields.io/badge/CSS3-1572B6

📌 Overview
This project is a full-stack simulation of a hyperlocal grocery delivery platform (inspired by Zepto/Blinkit). It combines an authentication layer with a feature-rich dashboard, demonstrating core SDE competencies:

✅ State Management — Cart, inventory, slots, and user session across multiple views

✅ Event-Driven Architecture — UI re-renders triggered by user interactions

✅ Real-Time Data Sync — Cart count, inventory bars, and slot heatmaps update instantly

✅ Dynamic Component Rendering — Product grids, cart items, and smart basket generated programmatically

The application starts with a login/signup overlay, validates credentials (demo mode), and seamlessly transitions to the main grocery interface without a page reload.

🚀 Live Demo
No backend required — runs entirely in the browser with sessionStorage persistence.

Feature	Description
Authentication	Email/password + Google mock (demo mode)
Product Catalog	8+ products with categories, pricing, discounts
Smart Cart	Add/remove items, quantity controls, dynamic pricing
AI Basket	ML-simulated predictions based on purchase patterns
Delivery Slots	Heatmap-styled slots (Low/Med/High demand)
Inventory Tracker	Animated stock level bars per category
Order Tracking	4-step order status with rider animation
🏗️ Architecture
text
┌─────────────────────────────────────────────────────────────┐
│                     Browser (Client-Side)                   │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ Login View  │───▶│ Main App    │───▶│ Views:      │      │
│  │ (Overlay)   │    │ (Container) │    │ Home/Smart/ │      │
│  └─────────────┘    └─────────────┘    │ Cart/Track  │      │
│                                         └─────────────┘      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Central State (cartItems)              │    │
│  │    └── updateCartUI() ──▶ re-renders all views      │    │
│  └─────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │           Session Storage (user persistence)         │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
Key Design Decisions
Decision	Rationale
Vanilla JS	No framework overhead — demonstrates core DOM manipulation skills
Centralized cartItems object	Single source of truth for cart state across all views
Modular render functions	renderHomeProducts(), renderCartMain(), renderSmartBasket() — each responsible for its own DOM region
Event delegation via onclick globals	Simplified debugging; all handlers defined on window
sessionStorage for auth	Persists user session across page refresh (demo mode)
📁 Project Structure
text
├── index.html               # Single entry point (combined login + app)
├── README.md                # This file
└── assets/                  # (Optional) Icons, fonts — uses Tabler CDN
Note: The entire application is contained in one HTML file — CSS, JS, and markup. This was intentionally designed for zero-dependency deployment.

