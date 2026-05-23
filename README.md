# Post-Evaluation Module
*Part of the E-Defense System*

## Overview

The Post-Evaluation Module is a centralized information management system designed to handle the critical transition between the defense proceedings and final institutional clearance. It automates the collection, consolidation, and processing of evaluation data from panelists and secretaries into a single, standardized official report.

By eliminating manual data entry errors and ensuring consistency through departmental rubrics, the module provides a secure environment where the Research Coordinator manages data integrity via **data-locking**, and the Panel Chair issues final verdicts and book-binding clearances.

## Tech Stack

- **Language:** PHP 8+ / TypeScript
- **Framework:** React Native for Web (Expo) / Vanilla PHP REST API
- **Database:** MySQL
- **Architecture:** Client-Server API Architecture with Context API State Management

## Installation Guide

### Clone the Repository

```bash
git clone https://github.com/Aandreyjiwoo/Post-Evaluation-Module---Quintela.git
cd Post-Evaluation-Module---Quintela
```

### Install Dependencies

```bash
# Start the XAMPP/WAMP Apache & MySQL servers

# In the Front-End directory
cd Front-End
npm install
npm run web
```

## Features

- **Automatic Consolidation**  
  Merges grades, remarks, and recommendations into a unified report based on departmental rubrics.

- **Verdict Management**  
  Enables the Panel Chair to assign official statuses such as:
  - Approved
  - Approved with Minor Revisions
  - Approved with Major Revisions
  - For Redefense

- **Data Integrity**  
  Implements data-locking to prevent modifications once the Research Coordinator generates the official report.

- **Book-binding Clearance**  
  Digital tracking for the transition from successful defense to final manuscript submission.

- **Role-Based Access**  
  Specialized dashboards for:
  - Research Coordinators
  - Panel Chairs
  - Students

- **History Tracking**  
  Stores and retrieves evaluation records across:
  - Title Defense
  - Review Defense
  - Final Defense

## Module Status

**Under Development**

## Database Entities

- `panelist_evaluations`
- `consolidated_reports`

## Branch

This module is developed under:

```bash
feature/post-evaluation-module
```

## Main System Repository

This module is part of the [E-Defense System](https://github.com/DkFerrer/E-Defense-System)

## Contributors

| Name | Role |
|------|------|
| Andrey Quintela | Backend Developer / Database Engineer |
