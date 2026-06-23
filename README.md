# IntelliMail

<p align="center">
<img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Elasticsearch-Search-005571?style=for-the-badge&logo=elasticsearch&logoColor=white" />
<img src="https://img.shields.io/badge/Slack-Integration-4A154B?style=for-the-badge&logo=slack&logoColor=white" />
<img src="https://img.shields.io/badge/Gmail-API-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
<img src="https://img.shields.io/badge/Groq-AI-000000?style=for-the-badge" />
<img src="https://img.shields.io/badge/Vercel-Frontend-000000?style=for-the-badge&logo=vercel" />
<img src="https://img.shields.io/badge/Render-Backend-46E3B7?style=for-the-badge&logo=render&logoColor=black" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/Multi--Tenant-SaaS-success?style=flat-square" />
<img src="https://img.shields.io/badge/OAuth%202.0-Authentication-blue?style=flat-square" />
<img src="https://img.shields.io/badge/JWT-Secured-orange?style=flat-square" />
<img src="https://img.shields.io/badge/AI-Powered-purple?style=flat-square" />
<img src="https://img.shields.io/badge/Vector%20Database-ChromaDB-red?style=flat-square" />
<img src="https://img.shields.io/badge/Cloud-Native-brightgreen?style=flat-square" />
<img src="https://img.shields.io/badge/Real--Time-Notifications-yellow?style=flat-square" />
</p>

Transform Your Inbox into an Intelligent Business Workflow Engine

🔗 Live Application: https://intelli-mail-one.vercel.app/login

IntelliMail is a modern AI-powered SaaS platform that automatically synchronizes, analyzes, classifies, and manages emails in real time.

Instead of manually reviewing hundreds of messages, IntelliMail leverages Large Language Models (LLMs), semantic search, vector embeddings, and workflow automation to instantly identify high-priority communications and deliver actionable alerts directly to Slack.

Designed with a cloud-native, multi-tenant architecture, IntelliMail combines intelligent email processing, enterprise-grade security, and real-time collaboration into a single unified platform.

⸻

🌟 Why IntelliMail?

Organizations lose valuable opportunities when important emails are buried inside crowded inboxes.

IntelliMail solves this challenge by:

✅ Automatically syncing unread emails from Gmail

✅ Using AI to understand sender intent

✅ Creating semantic embeddings for intelligent retrieval

✅ Enabling lightning-fast full-text search

✅ Delivering real-time Slack notifications for important messages

✅ Supporting secure multi-user SaaS deployment

Whether you’re managing client inquiries, recruitment emails, sales leads, or business communications, IntelliMail helps you focus on the messages that truly matter.

⸻

🚀 Core Platform Highlights

🔐 Enterprise Authentication & Security

* Secure Google OAuth 2.0 Authentication
* JWT-based session management
* Multi-tenant architecture with user-level data isolation
* Protected API endpoints across the platform
* Secure storage of OAuth credentials and integrations

📧 Intelligent Email Processing Pipeline

* Gmail API powered email synchronization
* Automated unread email ingestion
* AI-driven email intent classification
* Semantic vector embedding generation
* Full-text indexing using Elasticsearch
* Automated inbox organization workflow

🤖 AI-Powered Decision Engine

Using Large Language Models through the Groq API, IntelliMail can intelligently categorize incoming emails into actionable business categories such as:

* Interested
* Not Interested
* Meeting Booked
* Follow-Up Required
* High Priority Communications

This allows teams to react instantly instead of manually triaging inboxes.

⚡ Real-Time Slack Automation

* One-click Slack workspace integration
* OAuth-based Slack installation flow
* Dynamic user-specific webhook provisioning
* Rich Block Kit notifications
* Instant lead and opportunity alerts

☁️ Production-Ready Cloud Infrastructure

Fully deployed and running across modern cloud services:

* Frontend → Vercel
* Backend → Render
* Database → MongoDB Atlas
* Search Engine → Bonsai Elasticsearch
* Vector Database → ChromaDB

⸻

🛠 Technology Stack

Frontend Engineering

React 18 + Vite

High-performance SPA architecture with lightning-fast build times and optimized production bundles.

TypeScript

Strict type safety across the application, reducing runtime errors and improving maintainability.

Material UI (MUI)

Modern enterprise-grade user interface with responsive design principles.

React Router

Protected routes, authentication flows, OAuth callbacks, and secure navigation handling.

⸻

Backend Engineering

Node.js + Express

Scalable RESTful API architecture powering:

* Authentication
* Email synchronization
* Search operations
* Slack integrations
* AI processing workflows

TypeScript

End-to-end type-safe backend development for long-term scalability and maintainability.

JWT Authentication

Secure user authorization and protected resource access.

⸻

Databases & Data Infrastructure

MongoDB Atlas

Primary cloud database storing:

* User profiles
* OAuth credentials
* Slack configurations
* Platform metadata

Elasticsearch (Bonsai.io)

High-speed distributed search engine enabling:

* Full-text email search
* Instant retrieval
* Large-scale indexing

ChromaDB

Vector database supporting:

* Semantic search
* RAG pipelines
* Email embeddings
* Context-aware retrieval

⸻

AI & Third-Party Integrations

Google Gmail API

* Secure inbox synchronization
* Email retrieval and processing
* Label management
* OAuth authorization

Slack API

* Workspace installation
* Incoming webhooks
* Block Kit notifications
* Team collaboration workflows

Groq API + LLMs

Ultra-fast AI inference for:

* Email classification
* Intent detection
* Workflow automation
* Smart prioritization

⸻

🔄 End-to-End Workflow

1️⃣ Secure User Onboarding

Users authenticate using Google OAuth.

The backend securely provisions accounts, stores Google access tokens, and generates JWT-based sessions for authenticated platform access.

⸻

2️⃣ Slack Workspace Integration

Users connect their Slack workspace directly from the IntelliMail dashboard.

After authorization, IntelliMail securely stores a dedicated webhook associated with the selected Slack channel.

⸻

3️⃣ Intelligent Email Synchronization

When users initiate synchronization:

* Emails are fetched through Gmail API
* Content is indexed in Elasticsearch
* Embeddings are generated and stored in ChromaDB
* Groq-powered AI classifies intent
* Processed emails are automatically marked as handled

⸻

4️⃣ Real-Time Business Alerts

When high-value opportunities are detected:

* AI identifies the importance level
* Slack webhook is retrieved
* Rich Block Kit notifications are generated
* Alerts are delivered instantly to the user’s workspace

Result: Critical opportunities reach the user within seconds.

⸻

🎨 Premium SaaS User Experience

A major frontend modernization effort was completed to elevate IntelliMail to modern SaaS standards.

Highlights

* Interactive analytics dashboard
* Dynamic category visualizations
* Animated statistics and insights
* Smooth loading transitions
* Non-blocking asynchronous data fetching
* Responsive mobile-friendly design
* Optimized pagination system
* Consistent modern UI architecture

The result is a polished experience that feels comparable to modern commercial SaaS products.

⸻

📸 Platform Preview

1. Landing Page
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/832201b9-977b-47cb-99e3-04f86eb0c9a8" />


2. Dashboard
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/3a8fa59d-3577-4c42-8565-18cf180a4160" />


3. Statistics Dashboard
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/13bbe41c-0e31-4f03-9375-4bce68434c18" />


4. Settings & Integrations
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/f1bd3ea5-f39e-4039-8cc1-8a369ab5c956" />


⸻

💡 Key Engineering Concepts Demonstrated

* Multi-Tenant SaaS Architecture
* OAuth 2.0 Authentication Flows
* JWT Authorization
* REST API Development
* Cloud-Native Deployment
* AI-Powered Workflow Automation
* Vector Databases & Embeddings
* Elasticsearch Search Infrastructure
* Event-Driven Notifications
* Third-Party API Integrations
* Full-Stack TypeScript Development
* Production Deployment & Scaling
