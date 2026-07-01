# AI Prompt Sharing & Marketplace Platform — Client

A community-driven, feature-rich frontend marketplace for discovering, sharing, and managing AI prompts across multiple platforms, including ChatGPT, Gemini, Claude, Midjourney, and DALL-E. This application features dedicated role-based dashboards, smooth animations, responsive analytics, and robust client-side routing.

---

## 🔗 Live Link

* **Frontend Client:** [https://ai-prompt-sharing-client-nine.vercel.app/](https://ai-prompt-sharing-client-nine.vercel.app/)

---

## 🚀 Core Features

### 🔐 Authentication & Authorization
* **Hybrid Security:** Firebase Authentication (Email/Password & Google OAuth) paired with JWT-based session management stored in secure `httpOnly` cookies.
* **Role-Based Access Control:** Tailored experiences for **Users**, **Creators**, and **Admins**.
* **Smart Routing:** Strictly protected client-side routes with automatic redirect handling for unauthorized traffic.

### 🌐 Public Experience
* **Advanced Discovery:** Server-side search, multi-criteria filtering (category, AI tool, difficulty level), and flexible sorting options (latest, most popular, most copied).
* **Engaging UI:** Home page showcases dynamically loaded featured prompts, a Top Creators leaderboard, and interactive community reviews.

### 👤 User Dashboard
* **Prompt Management:** List new prompts (3-prompt ceiling for the free tier) and update or delete personal submissions.
* **Personalization:** Manage your saved bookmarks, track your review history, and view your current premium subscription status.

### 🎨 Creator Dashboard
* **Visual Analytics:** Performance analytics driven by interactive Recharts visualizations.
* **Insights:** Track copy count breakdowns per prompt and watch your prompt growth trend over time.

### 🛡️ Admin Dashboard
* **Moderation Center:** Review, approve, reject (with custom feedback), or feature prompts. Handle community content reports with options to remove, warn, or dismiss.
* **Platform Management:** Overlook user roles, delete problematic accounts, monitor production payment transactions, and audit platform-wide analytical metrics.

### 💎 Premium Ecosystem
* **Stripe Checkout:** Secure integration for a one-time $5 lifetime payment.
* **Unlocks:** Grants immediate access to hidden premium prompt content and lifts the 3-prompt creation ceiling forever.

---

## 🛠️ Technology Stack

### Core Architecture
* **React 19.2:** UI component rendering layer.
* **React Router DOM 7.18:** Client-side routing and layout management.
* **Vite 8.1:** Lightning-fast build tool and development server.
* **TailwindCSS 4.3 & DaisyUI 5.5:** Utility-first styling paired with modern, pre-built semantic components.

### State, Data & Forms
* **@tanstack/react-query 5.101:** Highly efficient server-state management, caching, and background synchronization.
* **Axios 1.18:** Interceptor-configured HTTP client for backend communication.
* **React Hook Form 7.80:** Performance-focused form management and instant validation.

### UI Enhancements & Charts
* **Framer Motion 12.41:** Smooth, declarative fluid entrance animations.
* **Recharts 3.9:** Composable, responsive data visualization charts.
* **React Toastify 11.1:** Non-blocking real-time toast alerts.

### Payments
* **@stripe/stripe-js 9.8 & @stripe/react-stripe-js 6.6:** Secure, PCI-compliant Stripe element components.

---

## 📐 Project Structure

```text
src/
├── components/       # Reusable global UI components
├── layouts/          # Layout structures (Main, Dashboard templates)
├── pages/            # Feature-driven view components
│   ├── Auth/         # Login, Register, and Account recovery
│   ├── Home/         # Landing hero, grids, and leaderboards
│   ├── AllPrompts/   # Searchable prompt marketplace list
│   ├── PromptDetails/# Detailed single prompt viewing & logic
│   ├── Payment/      # Stripe credit card elements checkout
│   └── Dashboard/    # Contextual User, Creator, and Admin views
├── hooks/            # Custom React utility hooks
├── router/           # Client-side route configuration mappings
├── providers/        # Global React Context providers (Auth, QueryClient)
└── firebase/         # Firebase app initialization SDK config
