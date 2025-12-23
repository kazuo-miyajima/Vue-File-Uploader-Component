# Vue 3 Reusable DropZone Component (TypeScript)

### 🏗 Modular Design for File Upload Workflows
**"Separation of Concerns" — A clean, reusable component-based approach to file ingestion in Vue 3.**

This project demonstrates the transition from imperative Vanilla JS event handling to a declarative, component-driven architecture using **Vue 3 (Composition API)** and **TypeScript**.

---

## 💡 The Architectural Goal

In my previous Vanilla JS projects (like LinkReplacer), UI and logic were tightly coupled. This experiment aims to:
- **Componentize the UI:** Decouple the "Drop Area" logic into a dedicated `<DropZone />` component.
- **Custom Event Emitting:** Use `@dropped` events to pass data from child to parent, keeping the business logic centralized in the main app.
- **Type Safety:** Leverage TypeScript to ensure robust file handling and minimize runtime errors.

## ✨ Key Features

- **Reusable DropZone:** A standalone component that can be dropped into any Vue project requiring file input.
- **Clean Event Flow:** The parent component remains "clean," focusing only on what to do with the file (e.g., server upload, NLP processing) rather than how to handle the drag-and-drop events.
- **Composition API:** Utilizes `script setup` and `ref` for modern, readable, and high-performance reactivity.

## 🛠 Tech Stack

- **Framework:** Vue 3 (Composition API)
- **Language:** TypeScript
- **Tooling:** Vite (Standard for modern Vue development)

---

## 👤 Learning Journey

As a **Technical Editor** moving toward **Full-Stack Automation**, I am evolving my toolset from script-based automation to scalable web applications. 

Learning Vue 3 allows me to:
1. Build more complex dashboards for my publishing tools.
2. Manage global states for multi-step data processing.
3. Deliver a professional, reactive UX that matches modern web standards.
