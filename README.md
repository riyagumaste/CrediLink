
# CrediLink – Financial Trust Intelligence Platform

CrediLink is a financial trust intelligence platform designed to help small and growing businesses establish credibility through transaction history, payment behaviour, and cash-flow insights.

It aims to provide a unified view of business financial reliability through transaction tracking, counterparty insights, and trust assessments.

## Problem Statement

Small and growing businesses often struggle to establish financial credibility due to fragmented transaction records and limited visibility into their payment behaviour. CrediLink aims to address this gap by transforming business financial data into structured insights about financial reliability.

## Key Features

- **Dashboard:** Centralised interface for viewing business financial activity and trust indicators.
- **Transaction Management:** Interface for recording business inflows, outflows, payment statuses, and transaction dates.
- **Cash Flow Watch:** Designed to monitor receivables, overdue payments, and cash-flow patterns.
- **Trust Passport:** Presents an explainable view of business financial reliability through trust indicators.
- **Exposure Review:** Designed to identify potential financial exposure and counterparty concentration risks.
- **Counterparty Profile:** Provides an interface for viewing counterparty information and transaction relationships.
- **AskCredi:** Conversational interface for interacting with the platform's financial insights.

## Technology Stack

### Frontend
- React.js
- JavaScript
- CSS

### Backend & Database
- Supabase
- PostgreSQL

### Development Tools
- Git and GitHub
- Visual Studio Code
- Vite

## Project Structure

```text
CrediLink/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── AppLayout.jsx
│   │   ├── AppLayout.css
│   │   └── Sidebar.jsx
│   ├── lib/
│   ├── pages/
│   │   ├── AskCredi.jsx
│   │   ├── CashFlowWatch.jsx
│   │   ├── CounterpartyProfile.jsx
│   │   ├── Dashboard.jsx
│   │   ├── ExposureReview.jsx
│   │   ├── LenderView.jsx
│   │   ├── TransactionForm.jsx
│   │   ├── TrustPassport.jsx
│   │   └── Verification.jsx
│   ├── services/
│   ├── supabase/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── .env.local
├── .gitignore
├── package.json
├── package-lock.json
├── eslint.config.js
├── index.html
├── vite.config.js
└── README.md
```

## How to start:

### Prerequisites
- Node.js and npm
- Supabase project credentials for backend integration

### Installation

1. **Clone the repository:**

   ```bash
   git clone <repository-url>
   ```

2. **Navigate to the project directory:**

   ```bash
   cd CrediLink
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

4. **Configure environment variables:**

   Create a `.env.local` file in the project root and add your Supabase credentials:

   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

5. **Start the development server:**

   ```bash
   npm run dev
   ```

## Current Project Status

CrediLink was developed as a collaborative team project for the Innovation Unbound hackathon by CodeChef, with frontend modules and a Supabase/PostgreSQL database architecture.

The React frontend includes the dashboard, transaction management, counterparty profile, and additional platform pages. However, the Supabase database is currently unavailable, so backend-dependent functionality and live data operations cannot presently be verified.

Our team is working on restoring the database so that a working supabase instance can be used to restore full application functionality.

---

**CrediLink – Making Business Financial Trust More Transparent.**
