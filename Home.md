# Project Wiki: Cinema Ticketing Platform

Welcome to the project wiki! This document outlines the project's goals, development roadmap, and current status.

## Summary

This project aims to develop a full-stack web application for a **cinema ticketing platform**, inspired by BookMyShow. It will feature a **scalable backend service** providing RESTful APIs for all core functionalities, a **dynamic frontend** for user interaction, and a **robust PostgreSQL database** to manage all application data. The end goal is a fully tested and deployed platform that allows users to browse movies, select showtimes, and book seats seamlessly.

## Project Roadmap

This roadmap outlines the key milestones for the project, from conception to deployment.

- [x] **Phase 1: Database Design & Visualization**
  - Visualize the database structure using an ER diagram.

- [x] **Phase 2: Database Construction**
  - Write and execute the SQL script to create the database schema and tables in PostgreSQL.

- [ ] **Phase 3: Backend Development**
  - Set up the backend project structure (Next.js/Node.js).
  - Implement API endpoints for all core functionalities (users, movies, bookings, etc.).

- [ ] **Phase 4: Database Seeding**
  - Create a script to populate the `Movie`, `Cast`, and `Director` tables with data using an external API (like TMDb).

- [ ] **Phase 5: Backend & Database Integration**
  - Connect the backend services to the PostgreSQL database using an ORM (Prisma).
  - Ensure all API endpoints can successfully read from and write to the database.

- [ ] **Phase 6: Frontend Development**
  - Develop the user interface components (movie listings, seat selection map, etc.).
  - Build out all pages and user flows.

- [ ] **Phase 7: Frontend & Backend Integration**
  - Connect the frontend application to the backend APIs.
  - Ensure data flows correctly between the client and the server.

- [ ] **Phase 8: Hosting & Deployment**
  - Deploy the PostgreSQL database.
  - Deploy the backend service.
  - Deploy the frontend application.

- [ ] **Phase 9: Testing**
  - Perform end-to-end testing of all features.
  - Conduct user acceptance testing (UAT).
  - Fix any identified bugs.

## Current Status

**Status: In Progress**

The foundational **database work is complete**. The team has successfully visualized the required data structure and has created the corresponding tables and constraints in the PostgreSQL database. The `schema.sql` file is available on the main branch of the repository.

The project is now moving into **Phase 3: Backend Development**. The immediate next steps will be to set up the project scaffolding and begin implementing the core API routes.