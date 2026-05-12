# 🩺 Glucoku — Smart Non-Invasive Glucose Monitoring

<div align="center">

**An AI-powered glucose monitoring companion app with real-time IoT device integration, food scanning, and personalized health insights.**

[Live Demo](https://gordonlamyc.github.io/glucoku-my-care-main) · [Report Bug](https://github.com/gordonlamyc/glucoku-my-care-main/issues) · [Request Feature](https://github.com/gordonlamyc/glucoku-my-care-main/issues)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧠 About

**Glucoku** is a mobile-first web application designed for non-invasive glucose monitoring. It integrates with a Blynk-connected IoT sensor device to provide real-time blood glucose readings (in mmol/L), and leverages Azure OpenAI GPT-4o for AI-powered food analysis and a conversational health chatbot.

Built for users managing diabetes, Glucoku empowers them with tools to scan meals, log glucose data, receive personalized dietary advice, and track trends — all from a single, beautiful interface.

Build by the team : Tang Jac Tze, Lam Yean Chin, Hee Zhi Ding, Ng Mun Shen, Fu Ly Ning, Choo Zi Ying

---

## ✨ Features

| Feature | Description |
|---|---|
| **📊 Real-Time Dashboard** | Live glucose readings from a Blynk IoT sensor with auto-refresh every 5 seconds |
| **📸 AI Food Scanner** | Capture a photo of your meal — GPT-4o identifies the food, estimates carbs, and predicts glucose spike |
| **💬 AI Health Chatbot** | Chat with "Glucoku" — an AI assistant that understands your glucose history and provides personalized advice |
| **📝 Glucose Log** | Track and review your glucose readings, meals, and notes over time |
| **💡 Health Advice** | Curated tips and dietary guidance for diabetes management |
| **📱 QR Device Verification** | Scan a QR code to verify and link your IoT glucose monitoring device |
| **⚙️ Settings** | Personalize your app experience |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) |
| **Build Tool** | [Vite 5](https://vitejs.dev/) |
| **Styling** | [Tailwind CSS 3](https://tailwindcss.com/) |
| **UI Components** | [shadcn/ui](https://ui.shadcn.com/) + [Radix Primitives](https://www.radix-ui.com/) |
| **Charts** | [Recharts](https://recharts.org/) |
| **AI / Vision** | [Azure OpenAI GPT-4o](https://azure.microsoft.com/en-us/products/ai-services/openai-service) |
| **IoT Integration** | [Blynk Cloud API](https://blynk.io/) |
| **State Management** | [Zustand](https://zustand-demo.pmnd.rs/) (via appStore) |
| **Routing** | [React Router v6](https://reactrouter.com/) (HashRouter) |
| **HTTP Client** | [Axios](https://axios-http.com/) |
| **Deployment** | [GitHub Pages](https://pages.github.com/) via `gh-pages` |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) (comes with Node.js)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/gordonlamyc/glucoku-my-care-main.git

# 2. Navigate to the project directory
cd glucoku-my-care-main

# 3. Install dependencies
npm install

# 4. Create your environment file (see section below)
cp .env.example .env
# Then edit .env with your actual API keys

# 5. Start the development server
npm run dev
```

The app will be available at `http://localhost:8080/` (or the next available port).

---

## 🔐 Environment Variables

This project requires API keys to function. **These are stored in a `.env` file that is excluded from git.**

Create a `.env` file in the project root (or copy from `.env.example`):

```env
# Azure OpenAI Configuration
VITE_AZURE_ENDPOINT=https://your-azure-endpoint.cognitiveservices.azure.com/openai/deployments/your-deployment/chat/completions?api-version=2025-01-01-preview
VITE_AZURE_API_KEY=your_azure_api_key_here

# Blynk IoT Configuration
VITE_BLYNK_AUTH_TOKEN=your_blynk_auth_token_here
VITE_BLYNK_API_URL=https://blynk.cloud/external/api/get
```

| Variable | Description | Required |
|---|---|---|
| `VITE_AZURE_ENDPOINT` | Full Azure OpenAI deployment endpoint URL | ✅ Yes |
| `VITE_AZURE_API_KEY` | Azure OpenAI API key | ✅ Yes |
| `VITE_BLYNK_AUTH_TOKEN` | Auth token for your Blynk IoT device | ✅ Yes |
| `VITE_BLYNK_API_URL` | Blynk Cloud REST API base URL | ✅ Yes |

> **⚠️ Never commit your `.env` file to version control.** The `.gitignore` is pre-configured to exclude it.

---

## 📁 Project Structure

```
glucoku-my-care-main/
├── public/                  # Static assets
├── src/
│   ├── components/          # Reusable UI components (shadcn/ui, Layout, etc.)
│   ├── hooks/               # Custom React hooks
│   ├── lib/                 # Utilities, stores, and helpers
│   ├── pages/               # Route-level page components
│   │   ├── Dashboard.tsx    # Main dashboard with live glucose display
│   │   ├── Scanner.tsx      # AI food scanner (camera + GPT-4o)
│   │   ├── Chatbot.tsx      # AI health chatbot
│   │   ├── GlucoseLog.tsx   # Glucose reading history
│   │   ├── Advice.tsx       # Health tips and dietary guidance
│   │   ├── Settings.tsx     # App settings
│   │   ├── VerifyDevice.tsx # QR-based IoT device verification
│   │   └── DeviceVerification.tsx
│   ├── App.tsx              # Root component with routing
│   ├── main.tsx             # Entry point
│   └── index.css            # Global styles
├── .env                     # 🔒 API keys (git-ignored)
├── .env.example             # Template for environment variables
├── .gitignore               # Git ignore rules
├── index.html               # HTML entry point
├── package.json             # Dependencies and scripts
├── tailwind.config.ts       # Tailwind CSS configuration
├── tsconfig.json            # TypeScript configuration
└── vite.config.ts           # Vite configuration
```

---

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run deploy` | Deploy to GitHub Pages |

---

## 🌐 Deployment

This project is configured for **GitHub Pages** deployment:

```bash
# Build and deploy to GitHub Pages
npm run deploy
```

This runs `vite build` and publishes the `dist/` folder using `gh-pages`.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is private and not currently licensed for public distribution.

---

<div align="center">

**Built with ❤️ by the Glucoku Team**

</div>
