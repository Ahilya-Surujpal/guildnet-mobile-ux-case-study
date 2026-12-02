# 🎮 Guildnet — All-in-One Gaming Community Mobile App

A native Android product concept, competitive research study, and UI/UX case study developed during my final-year BCAD mobile development module (Team *Code Hijackers*). **Guildnet ("Where Gamers Unite")** solves platform fragmentation for gamers by combining real-time squad chat, structured community forums, and community-driven game wikis into a single mobile ecosystem.

![Guildnet Logo](guildnet-logo.jpeg)

---

## 🎯 The Problem & Opportunity
Modern gamers constantly switch between three separate platforms to coordinate and learn: **Discord** for real-time voice/text chat, **Reddit** for threaded community discussions, and **Fandom** for game guides and wikis. 

Our goal was to design a unified Android platform that eliminates app-switching friction while tailoring accessibility for South African users through **offline caching** and **bilingual support (English & isiZulu)**.

---

## 🔍 My Role & Key Contributions
Working in a 4-member Agile team, I led **competitor research, requirements collection, brand identity, information architecture, and mobile UI/UX design**:
* **Market & Competitor Research:** Investigated **Discord, Reddit, and Fandom** across user demographics, behavioral patterns, UX friction points, and mobile architecture to establish an evidence-based feature adoption strategy.
* **Requirements Collection & Specification:** Gathered and documented **95 Functional Requirements** and **12+ Architectural & Security Non-Functional Requirements** covering Single Sign-On (SSO), native Android biometric authentication, Room/SQLite offline queuing, and REST API validation.
* **Brand Identity & Logo Design:** Created the official **Guildnet** brand mark and visual identity system, establishing a purple-accented theme hierarchy across **Light Mode** and **Dark Mode** (plus user-selectable themes: *Royal Pacific, Sabeins,* and *Velvet Bloom*).
* **Information Architecture & Navigation Flow:** Designed the **End-to-End Navigation Flow Diagram**, separating the 3-step authentication flow (Splash → Login/Register → Biometric Auth) from a persistent 5-tab bottom navigation bar.
* **End-to-End Mobile UI/UX Design:** Designed **20 Light and Dark Mode screen prototypes across all 10 core user journeys**, prioritizing thumb-friendly navigation, clear loading/empty/error states, and offline sync indicators.

---

## 📊 Research Findings & Competitive Analysis
*Before designing a single screen, I collected demographic, behavioral, and usability data on three market leaders to identify what works—and what pain points Guildnet needed to solve:*

| Competitor | Research Insights Collected | UX Pain Points Identified | Resulting Guildnet Solution |
| :--- | :--- | :--- | :--- |
| **Discord** | ~70% of users under age 34; ~97% daily retention driven by instant voice/text channels across 32.6M+ servers. | Steep learning curve and cluttered server menus for casual or non-hardcore users. | **Squads:** Streamlined, game-specific real-time chat channels with clear online member counts. |
| **Reddit** | 90%+ users aged 18–50 (Gen Z fastest growing); valued for authentic peer-to-peer advice and upvote quality filtering. | Intimidating onboarding, complex layouts, and strict unwritten subreddit rules. | **Clans Forum:** Clean category filters (*Strategy, Builds, Patch Notes*) with rich-text posting and draft saving. |
| **Fandom** | Massive library of community-created game wikis and walkthroughs across thousands of franchises. | Heavy intrusive ads on mobile, overwhelming navigation, and web-only editing limitations. | **LoreVault:** Ad-free, searchable mobile guide hub with reading-time badges, bookmarking, and offline caching. |

---

## 📋 Requirements Collected & Solution Architecture
*Through stakeholder and user journey analysis, I structured the application's core functional scope so backend and Android developers could implement every feature cleanly using **MVVM + Clean Architecture** (Kotlin, Jetpack Compose, StateFlow, and Room Database):*

* **Authentication & Privacy (FR-01 to FR-06, NFR-11):** Single Sign-On (SSO) registration plus native Android fingerprint biometric authentication (with password fallback) that verifies identity without storing raw biometric data.
* **Offline-First Resilience (FR-62 to FR-72):** Local Room/SQLite caching allows users with intermittent mobile data to read bookmarked LoreVault guides and queue forum posts offline, automatically syncing when connectivity returns.
* **South African Localization & Personalization (FR-08 to FR-09, FR-79 to FR-83):** Full bilingual interface switching between **English and isiZulu**, alongside persistent theme preferences (*Light Mode, Dark Mode, Royal Pacific, Sabeins,* and *Velvet Bloom*).
* **Defensive UI States (FR-92 to FR-95):** Explicit specifications for loading skeletons, friendly empty-search states, and network error handling across every API-driven screen.

---

## 🗺️ Information Architecture & Navigation Flow
*To minimize cognitive load, I mapped the complete user navigation across two stages: a secure 3-step authentication flow leading into a persistent 5-tab bottom navigation bar (`Home`, `Squads`, `LoreVault`, `Clans`, `Profile`) with contextual sub-flows for real-time chat and discussion creation.*

![Guildnet Navigation Diagram](navigation-flow.png)

---

## 🎨 Mobile UI/UX Showcase (All 10 Screens — Light & Dark Modes)

### 1. Onboarding, Login & Biometric Security
*Streamlined 3-step authentication flow featuring the branded splash screen (`FrontPage`), Single Sign-On (SSO) / account login, and native Android fingerprint verification with password fallback.*

| **Screen** | **Light Mode** | **Dark Mode** |
| :--- | :---: | :---: |
| **Splash Screen** | ![Splash Light](FrontPage-light.png) | ![Splash Dark](FrontPage-dark.png) |
| **Login & Registration** | ![Login Light](login-light.png) | ![Login Dark](login-dark.png) |
| **Biometric Authentication** | ![Biometrics Light](Biometrics-light.png) | ![Biometrics Dark](Biometrics-dark.png) |

---

### 2. Home Dashboard & Squads Community Discovery
*Personalized central hub displaying player stats, recommended Squads, and trending discussions, paired with card-based community discovery showing active online member counts.*

| **Screen** | **Light Mode** | **Dark Mode** |
| :--- | :---: | :---: |
| **Home Dashboard** | ![Home Light](home-light.png) | ![Home Dark](home-dark.png) |
| **Squads Discovery** | ![Squads Light](squads-light.png) | ![Squads Dark](squads-dark.png) |

---

### 3. Real-Time Squad Chat, Clans Forum & Post Creation
*Chronological real-time squad messaging alongside structured forum threads (`Strategy`, `Builds`, `Patch Notes`) and a clean post editor supporting image attachments and saved drafts.*

| **Screen** | **Light Mode** | **Dark Mode** |
| :--- | :---: | :---: |
| **Real-Time Squad Chat** | ![Chat Light](chat-light.png) | ![Chat Dark](chat-dark.png) |
| **Clans Discussion Forum** | ![Clans Light](clans-light.png) | ![Clans Dark](clans-dark.png) |
| **Create Discussion Post** | ![New Post Light](new-post-light.png) | ![New Post Dark](new-post-dark.png) |

---

### 4. LoreVault Knowledge Hub & User Profile
*Searchable, category-filtered game guides with reading-time badges and bookmarking, paired with a gamified player profile showcasing ranks, badges, and language/theme settings.*

| **Screen** | **Light Mode** | **Dark Mode** |
| :--- | :---: | :---: |
| **LoreVault Game Guides** | ![LoreVault Light](LoreVailt-light.png) | ![LoreVault Dark](LoreVault-dark.png) |
| **User Profile & Settings** | ![Profile Light](profile-light.png) | ![Profile Dark](profile-dark.png) |

---

## 🛠️ Tools & Methodologies Used
* **Research & Business Analysis:** Competitive Benchmarking, Requirements Engineering (95 FRs / 12+ NFRs), Feature Prioritization, User Journey Mapping
* **UI/UX & Brand Design:** Logo & Brand Identity Design, Light/Dark Mode Design Systems, Information Architecture, HTML/CSS Prototyping, Draw.io
* **Technical Alignment:** Android MVVM Architecture, REST API Specification, Offline Sync Modelling
