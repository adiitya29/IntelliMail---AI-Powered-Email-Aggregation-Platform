# IntelliMail---AI-Powered-Email-Aggregation-Platform

Try the Project here ➡️ https://intelli-mail-one.vercel.app/login

IntelliMail is a cutting-edge, multi-tenant SaaS application designed to intelligently synchronize, classify, and manage your emails using advanced AI. By automating your inbox workflow, IntelliMail reads incoming emails, categorizes them using Large Language Models, indexes them for lightning-fast search, and triggers automated, real-time alerts to your personalized Slack workspace.

---

## 🚀 The Core Platform

We have completely modernized the architecture to provide a seamless, secure, and highly scalable experience for users. 

### Key Achievements:
- **Gmail API Integration:** Completely replaced legacy IMAP connections with the official Google Gmail API.
- **Robust OAuth 2.0:** Seamless "Sign in with Google" flow that securely manages access and refresh tokens.
- **Dynamic Slack Distribution:** Users can seamlessly install the IntelliMail Slack app directly into their own workspaces via OAuth.
- **Multi-Tenant Security:** Every email query and action is strictly sandboxed to the currently authenticated user using JWTs.
- **Cloud-Ready Infrastructure:** Fully deployed across Vercel (Frontend), Render (Backend), MongoDB Atlas, and Bonsai Elasticsearch.

---

## 🛠️ Technology Stack

### Frontend (Hosted on Vercel)
* **React 18** & **Vite**: For lightning-fast rendering and optimized production builds.
* **TypeScript**: Enforcing type safety across the entire client application.
* **Material UI (MUI)**: Providing a sleek, modern, and highly responsive user interface.
* **React Router**: Managing protected routes, OAuth callbacks, and secure user sessions.

### Backend (Hosted on Render)
* **Node.js** & **Express**: The core foundation of our high-performance REST API.
* **TypeScript**: Ensuring strict type checking and scalable maintainability.
* **JWT Authentication**: Protecting all endpoints and safely associating actions with logged-in users.

### Databases & Infrastructure
* **MongoDB Atlas**: Our primary cloud NoSQL database, securely storing User profiles, OAuth tokens, and Slack Webhook URLs.
* **Elasticsearch (Bonsai.io v7)**: Cloud-hosted search engine providing blazing-fast full-text search across thousands of synchronized emails.
* **ChromaDB**: The vector database powering our RAG (Retrieval-Augmented Generation) pipeline by storing semantic email embeddings.

### AI & API Integrations
* **Google Gmail API**: The backbone of our email synchronization, ensuring secure and performant inbox reading and modification.
* **Slack API**: Utilizing incoming webhooks and OAuth to push rich Block Kit notifications to users' Slack channels.
* **Groq API**: Leveraging blazing-fast inference with LLMs (like Llama 3) to automatically classify incoming emails (e.g., *Interested*, *Not Interested*, *Meeting Booked*).

---

## 🔄 Application Flow

### 1. Secure Onboarding
Users visit the IntelliMail web app and log in securely using **Google OAuth**. Our backend handles the callback, provisions the user account in MongoDB, securely stashes their Google API tokens, and issues a JWT session token to the frontend.

### 2. Slack Workspace Integration
From the IntelliMail settings dashboard, users click "Connect Slack". This triggers a dynamic **Slack OAuth** flow. Once authorized, Slack provisions a unique Webhook URL specifically for that user's selected channel, which IntelliMail securely saves to their profile.

### 3. Intelligent Sync & Processing
When a user clicks **"Sync Emails Now"**, IntelliMail connects to the Gmail API and fetches all unread messages. The data enters a powerful processing pipeline:
* **Indexing:** The email is pushed to **Elasticsearch** for instant keyword retrieval.
* **Embedding:** Content is converted into vector representations and stored in **ChromaDB**.
* **AI Classification:** The raw text is passed to **Groq LLMs** to intelligently categorize the intent of the sender.
* **Inbox Zero:** IntelliMail automatically removes the "UNREAD" label in Gmail so the email isn't processed twice.

### 4. Real-Time Actionable Alerts
If an email is classified as highly important—such as a potential client being **"Interested"**—IntelliMail immediately looks up the user's connected Slack webhook. A beautifully formatted Block Kit message is instantly fired into their Slack channel, notifying them of the hot lead so they can take immediate action!

---

## 🎨 Premium UI/UX & Frontend Engineering

We recently completed a comprehensive frontend overhaul to bring IntelliMail up to the highest standards of modern SaaS design:

- **Advanced Data Visualizations:** The Statistics Dashboard now features dynamically animated progress bars and color-coded category breakdowns, providing users with an instant, beautiful snapshot of their inbox analytics.
- **Seamless Pagination & Transitions:** Engineered a robust, non-blocking pagination system that keeps users oriented, gracefully dims content during fetches, and expertly manages DOM scroll containers to eliminate "jumping" UI elements.

-- 

## Some Snapshots of Screens:

1. Landing Page
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/2052f20c-296a-4485-8898-ebae2a64a7ab" />


2. Dashboard
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/b5ec7c19-69b7-453b-a261-1e372884ab3f" />


3. Statistics
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/2df0b998-e2ba-40d8-9b88-0961d5006eaf" />


4. Settings
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/a9371e2d-c2d3-4e3a-a4fd-475b0c87bbb0" />
