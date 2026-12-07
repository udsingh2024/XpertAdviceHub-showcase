# XpertAdviceHub: Role-Based Service Marketplace

> **Final year project (B.Tech CSE, MIT Moradabad, 2026–27).** The source code is in a private repository. This repo documents the architecture, features and tech stack. I'm happy to walk through the code or share read-only access during an interview.

XpertAdviceHub connects customers with verified experts across 25+ service categories (digital, home, legal, CA/tax, medical, education, travel). Customers post service requests, experts bid on them with Lead Coins, and payments are held in escrow and released by milestone. An AI assistant, XpertBot, helps every role in the platform.

🔗 **Live demo:** [xpertadvicehub.vercel.app](https://xpertadvicehub.vercel.app)

![MERN](https://img.shields.io/badge/Stack-MERN-47A248) ![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express) ![Socket.IO](https://img.shields.io/badge/Socket.IO-Redis_adapter-010101?logo=socketdotio) ![Razorpay](https://img.shields.io/badge/Payments-Razorpay-0C2451?logo=razorpay) ![Gemini](https://img.shields.io/badge/AI-Gemini_+_RAG-8E75B2?logo=googlegemini&logoColor=white)

## Roles

| Role | What they can do |
|---|---|
| Customer | Search verified experts, post service requests, review bids, pay into escrow, approve milestones, raise disputes, leave reviews |
| Expert | Browse the lead market, bid with Lead Coins, manage wallet and payouts, chat with customers |
| Admin | Verify experts, moderate services and reviews, handle disputes and refunds |
| Super Admin | Platform analytics, policies and configuration, risk alerts, AI review queue, financial reconciliation |

## Key features

- **Lead and bidding marketplace:** customers post leads, experts spend Lead Coins to bid, customers pick a winner
- **Escrow payments:** Razorpay checkout with webhook verification, milestone-based escrow release, auto-release worker, refunds and payouts
- **Double-entry style ledger:** ledger, transaction and idempotency-key models, financial outbox and a reconciliation worker so money is never counted twice
- **Real-time chat and notifications:** Socket.IO with a Redis adapter
- **XpertBot AI assistant:** Google Gemini with retrieval-augmented generation over platform policy documents, server-side role checks on every tool call, confidence scores and a human review queue for unanswered questions
- **Trust and safety:** dispute resolution, risk engine and risk alerts, security incident logging
- **Auth:** JWT with role-based access control, Google and LinkedIn OAuth (Passport), email OTP
- **Analytics dashboards:** Recharts dashboards for admins and super admins

## Architecture

```
React 18 + Vite (Vercel)
        │  REST + WebSocket
        ▼
Express 5 API (Render) ── Socket.IO ── Redis
        │
        ├── MongoDB (Mongoose, 30+ collections)
        ├── Razorpay (payments, webhooks)
        ├── Cloudinary (uploads)
        ├── Google Gemini (XpertBot, RAG)
        └── Background workers: escrow auto-release, reconciliation, storage cleanup
```

## Data model (main collections)

`user`, `service`, `lead`, `bid`, `transaction`, `ledger`, `payout`, `refund`, `dispute`, `review`, `conversation`, `message`, `notification`, `referral`, `policy`, `knowledgeDocument`, `knowledgeChunk`, `aiDecision`, `riskAlert`, `idempotencyKey`, `webhookEvent`

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS 4, DaisyUI, React Router, Framer Motion, Recharts, Socket.IO client |
| Backend | Node.js, Express 5, Socket.IO, Passport (Google, LinkedIn OAuth), JWT, Multer, Nodemailer |
| Data | MongoDB with Mongoose, Redis |
| Integrations | Razorpay, Cloudinary, Google Gemini (@google/genai) |
| DevOps | Render (API), Vercel (frontend), GitHub Actions, staging environment with a MongoDB replica set |
| Testing | Test suites for the escrow system, financial engine, AI chatbot, account deletion and auth flows |

## My role

<!-- Edit this section: say what you built yourself and what your teammates built. -->
- Designed the MongoDB schema and the role-based access model
- Built the Express API, escrow and ledger services, and the Razorpay integration
- Built the XpertBot assistant with Gemini and RAG

## Screenshots

**Landing page**

![XpertAdviceHub landing page](screenshots/Screenshot%20%28251%29.png)

| Popular services | Customer dashboard |
|---|---|
| ![Popular services](screenshots/Screenshot%20%28253%29.png) | ![Customer dashboard](screenshots/Screenshot%20%28254%29.png) |

| Expert profile builder | Admin CRM overview |
|---|---|
| ![Expert profile builder](screenshots/Screenshot%20%28255%29.png) | ![Admin CRM overview](screenshots/Screenshot%20%28252%29.png) |

## Author

**Uday Singh** · [Portfolio](https://ud-portfolio-sigma.vercel.app) · [LinkedIn](https://www.linkedin.com/in/uday-singh-dev/) · [GitHub](https://github.com/udsingh2024)
