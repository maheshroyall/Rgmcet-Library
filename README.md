# 📚 RGMCET Library Book Suggester

A full-stack book discovery web application built for **RGMCET** students to find relevant library titles and AI-backed recommendations tailored to their learning goals and career plans.

## Problem Identified

Students often know roughly what topic or career direction they want to pursue, yet library searches rely on rigid exact-title or keyword matching. As a result:

- Relevant books in the catalog are easy to miss if the phrasing differs from a student's query.
- Students lack quick context on whether a book matches their intended career path before going to the shelves.
- Comparing catalog availability against broader, AI-curated reading options usually requires jumping across multiple tools.

## How I Solve It

Instead of treating search as a single static lookup, the app pairs a structured student query with a backend-orchestrated response flow:

1. **Context-Rich Input:** Collects a target book name, intended career path, and learning description in one form.
2. **Dual-Track Results:** Sends the query to the backend (`POST /api/student-query`) so students can view **AI Suggested Top Books** alongside **Related Books from Rgmcet-Library**.
3. **Readable Summaries:** Cleans escaped text formatting from responses and keeps long AI summaries scannable with a **Show More / Show Less** toggle on responsive cards.

## Solution Overview

- **Frontend (`HomePage.jsx`):** Provides the query form, loading/error states, cover image rendering, expandable summary cards, and mobile-friendly layout adjustments.
- **Backend API (Spring Boot):** Exposes `/api/student-query`, processes student queries, coordinates AI suggestion generation, and queries library records.
- **Database (MongoDB):** Stores library catalog records and supporting document data for fast retrieval and matching.

## Tech Stack

- **Frontend:** React (Vite)
- **Backend:** Spring Boot
- **Database:** MongoDB

## Getting Started

### Prerequisites

- Node.js (v18+ recommended) and npm
- Java & Maven/Gradle (for running the Spring Boot backend)
- MongoDB instance configured for the backend

### Run the Frontend

```bash
npm install
npm run dev