# Architecture Overview

This document provides a high-level explanation of the system architecture for the migration of Power BI reports to a custom React-based reporting platform. This overview is designed to help the client understand the end-to-end flow of data from source systems to the final user interface.

## High-Level Architecture Diagram

```mermaid
graph LR
    subgraph Data Sources
        A[Databricks]
        B[SharePoint]
        C[Enterprise Data]
    end

    subgraph Data Engineering & Storage
        D[ETL Pipeline\nExtraction, Transformation, Load]
        E[(PostgreSQL Database\nOptimized Storage)]
    end

    subgraph Backend Services
        F[REST APIs\nAuthentication, Querying, Pagination]
    end

    subgraph Frontend Application
        G[React-based Visuals Replacing Power BI\nInteractive Dashboards & Reports]
    end

    A -->|Raw Data| D
    B -->|Raw Data| D
    C -->|Raw Data| D
    D -->|Clean, Transformed Data| E
    E -->|Queried Data| F
    F -->|JSON Payloads| G
```

*(Note: The diagram above uses Mermaid syntax. If viewed in a compatible Markdown viewer, it will render as a visual flowchart.)*

## Component Breakdown

The architecture is divided into four main layers, ensuring modularity, scalability, and performance.

### 1. Data Sources Layer
*   **What it does:** This is where the raw data currently lives. It includes platforms like Databricks, SharePoint lists/documents, and other existing enterprise data sources.
*   **Client Benefit:** We are tapping into existing, trusted data silos without disrupting the systems that generate this data.

### 2. Data Engineering & Storage Layer (PostgreSQL)
*   **What it does:** Data is extracted from the source systems via ETL (Extract, Transform, Load) pipelines. The data is cleansed, business logic and transformations are applied, and it is then loaded into a highly optimized PostgreSQL relational database.
*   **Client Benefit:** By pre-processing and storing the data in a dedicated relational database, we ensure that the dashboards load instantly and run complex calculations efficiently, without overloading the original source systems.

### 3. Backend Services Layer (REST APIs)
*   **What it does:** A secure API layer sits between the database and the frontend application. It handles requests from the dashboards, queries the PostgreSQL database, and returns the necessary data (often as JSON). It also handles critical functions like user authentication (JWT/OAuth), authorization (role-based access), filtering, sorting, and pagination.
*   **Client Benefit:** This acts as a secure "gatekeeper." It ensures that users only see the data they are authorized to see, and it standardizes how the frontend asks for data, making future updates or mobile apps much easier to build.

### 4. Frontend Application Layer (React)
*   **What it does:** This is the visible replacement for Power BI. It is a modern, responsive web application built using React. It consumes the APIs to display interactive charts, tables, and dashboards. It supports features like drill-downs, filtering, and exporting (to Excel/PDF).
*   **Client Benefit:** A completely custom, branded, and intuitive user interface tailored exactly to business needs, free from the licensing constraints or structural limitations of out-of-the-box Power BI.
