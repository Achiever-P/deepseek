# Deep Seek AI

A full-stack AI chat application built using Next.js, inspired by Deep Seek’s conversational AI platform. This project replicates core AI chat features such as multi-chat sessions, persistent chat history, secure authentication, and a modern, responsive UI with rich markdown and code rendering.

![IMG_20260121_160801](https://github.com/user-attachments/assets/2126d1ba-4b85-45dd-9346-1b7e56693b3e)

---

## 🚀 Features

💬 AI-powered chat interface with typing animation

📁 Multiple chat sessions with rename & delete support

🧠 Persistent chat history stored in MongoDB

🔐 Secure authentication via Clerk (Email & Google)

🧾 Markdown rendering with syntax-highlighted code blocks

🔔 Toast notifications for user feedback

📱 Fully responsive design with mobile sidebar toggle

📎 QR code support for app access

---

## 🛠️ Technologies Used –

Next.js – Full-stack framework for frontend and API routes

Clerk – Authentication, user management, and webhooks

MongoDB Atlas – Database for users and chat history

Deep Seek API – AI responses (OpenAI-compatible)

React Context API – Global state management

Tailwind CSS – Modern, responsive UI styling

Axios – API communication

React Markdown & Prism.js – Markdown parsing and code syntax highlighting

React Hot Toast – Notifications and alerts

---

## 🧩 Core Components

Sidebar – Collapsible UI showing recent chats, profile info, QR code, and actions

Prompt Box – Text input with submit handling and send-state feedback

Message Component – Role-based rendering with markdown & code support

App Context – Centralized state for chats, user, and loading states

API Routes – CRUD operations for chats and AI message handling

Webhooks – Clerk user sync with MongoDB

---

## 🧪 Backend Capabilities

Create, fetch, rename, and delete chat sessions

Store AI conversations securely per user

Sync user lifecycle events via Clerk webhooks

Protected routes using Clerk tokens

---

This project demonstrates real-world full-stack AI integration, combining authentication, database persistence, scalable API design, and a polished user experience. Ideal for learning modern AI app development and production-ready deployment.
