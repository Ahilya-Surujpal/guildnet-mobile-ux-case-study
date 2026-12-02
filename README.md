# 🎮 Guildnet — All-in-One Gaming Community Mobile App

A native Android product concept and UI/UX case study developed during my final-year BCAD mobile development module (Team *Code Hijackers*). **Guildnet ("Where Gamers Unite")** solves platform fragmentation for gamers by combining real-time squad chat, structured community forums, and community-driven game wikis into a single mobile ecosystem.

![Guildnet Logo](guildnet-logo.jpeg)


---

## 🎯 The Problem & Opportunity
Modern gamers constantly switch between three separate apps to coordinate and learn: **Discord** for real-time voice/text chat, **Reddit** for threaded community discussions, and **Fandom** for game guides and wikis. 

Our goal was to design a unified Android platform that eliminates app-switching friction while tailoring accessibility for South African users through **offline caching** and **bilingual support (English & isiZulu)**.

---

## 🔍 My Role & Key Contributions
Working in a 4-member Agile team, I led **competitor research, requirements analysis, brand identity, information architecture, and mobile UI/UX design**:
* **Competitive Benchmarking & Research:** Analyzed **Discord, Reddit, and Fandom** across target demographics, UX strengths, onboarding friction, and technical architecture to define Guildnet's core feature adoption strategy.
* **Brand Identity & Logo Design:** Created the official **Guildnet** brand mark and visual identity system, establishing a purple-accented theme hierarchy across **Light Mode** and **Dark Mode** (plus user-selectable themes: *Royal Pacific, Sabeins,* and *Velvet Bloom*).
* **Navigation Architecture:** Designed the **End-to-End Navigation Flow Diagram**, separating the 3-step authentication flow (Splash → SSO/Login → Biometric Auth) from a persistent 5-tab bottom navigation bar.
* **End-to-End Mobile UI Design:** Designed **15 interactive Light and Dark Mode screen prototypes**, prioritizing thumb-friendly bottom navigation, clear empty/loading states, and offline sync indicators.
* **Requirements Specification:** Co-authored **95 Functional Requirements** and **12+ Architectural & Security Non-Functional Requirements** covering SSO, Android Biometric API integration, Room/SQLite offline queuing, and REST API validation.

---

## 📊 Competitive Analysis & Feature Adoption Matrix
*Before designing a single screen, I evaluated three market leaders to identify what works—and where existing platforms frustrate users:*

| Competitor | Core Strength Adopted | UX Weakness Solved in Guildnet | Resulting Guildnet Feature |
| :--- | :--- | :--- | :--- |
| **Discord** | Instant real-time messaging & server organization | Steep learning curve and clutter for casual users | **Squads:** Streamlined, game-specific real-time chat channels |
| **Reddit** | Topic-based threaded discussions & peer advice | Intimidating onboarding & complex subreddit rules | **Clans Forum:** Clean category filters (*Strategy, Builds, Patch Notes*) + draft saving |
| **Fandom** | Rich community-created game guides & wikis | Heavy ads, cluttered mobile navigation, & web-only editing | **LoreVault:** Ad-free, searchable mobile guide hub with bookmarking & offline access |

---

## 🗺️ Information Architecture & Navigation Flow
*To minimize cognitive load, the navigation structure separates onboarding security from core community features—using a persistent bottom navigation bar (`Home`, `Squads`, `LoreVault`, `Clans`, `Profile`) and contextual sub-flows for chat and post creation.*

![Guildnet Navigation Flow](navigation-flow.png)

---

## 🎨 Mobile UI/UX Showcase (Interactive Light & Dark Mode Screens)
> 💡 **Note:** The UI prototypes below were built as interactive HTML mockups. **Click any link in the table below to open and view the rendered screen in your browser.**

| Screen / Feature | Light Mode Prototype | Dark Mode Prototype |
| :--- | :---: | :---: |
| **Authentication (Login)** | — | [Click to View Login (Dark)](https://github.io) |
| **Home Dashboard** | [Click to View Home (Light)](https://github.io) | [Click to View Home (Dark)](https://github.io) |
| **Squads Discovery** | [Click to View Squads (Light)](https://github.io) | [Click to View Squads (Dark)](https://github.io) |
| **Real-Time Squad Chat** | [Click to View Chat (Light)](https://github.io) | [Click to View Chat (Dark)](https://github.io) |
| **Clans Discussion Forum** | [Click to View Clans (Light)](https://github.io) | [Click to View Clans (Dark)](https://github.io) |
| **Create Discussion Post** | [Click to View New Post (Light)](https://github.io) | [Click to View New Post (Dark)](https://github.io) |
| **LoreVault Game Guides** | [Click to View LoreVault (Light)](https://github.io) | [Click to View LoreVault (Dark)](https://github.io) |
| **Player Profile & Settings** | [Click to View Profile (Light)](https://github.io) | [Click to View Profile (Dark)](https://github.io) |

---

## 📋 Key Requirements & Technical Alignment
*Designed in close alignment with Android **MVVM + Clean Architecture** (Kotlin, Jetpack Compose, StateFlow, and Room Database) so engineering teammates could implement every screen without rework:*
* **Offline-First Resilience:** Local Room/SQLite caching lets users read bookmarked LoreVault guides and queue posts offline, automatically syncing when connectivity returns.
* **Localization & Accessibility:** Full interface support for **English and isiZulu**, persistent theme preferences, and explicit loading, empty, and error states across every API-driven screen.
* **Privacy-First Biometrics:** Delegates fingerprint verification to Android's native Biometric API rather than storing sensitive biometric data in the app database.

---

## 🛠️ Tools & Methodologies Used
* **Research & Business Analysis:** Competitive Benchmarking, Requirements Engineering (FR/NFR), Feature Prioritization, User Journey Mapping
* **UI/UX & Brand Design:** Logo & Brand Identity Design, Light/Dark Mode Design Systems, Information Architecture, HTML/CSS Prototyping, Draw.io
* **Technical Alignment:** Android MVVM Architecture, REST API Specification, Offline Sync Modelling
