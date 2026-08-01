# Architecture Overview

This document provides a high-level explanation of the system architecture for the migration of the ACOT Power BI dashboard to a custom React-based reporting platform. This overview is designed to help the client understand the end-to-end flow of data from the source system to the final user interface, alongside operational integrations like CI/CD and monitoring.

## High-Level Architecture Diagram

```mermaid
graph LR
    %% Operations & Orchestration
    Git[Git\nCI/CD] -.->|Deploys to| EKS

    Airflow[AWS Airflow\nMonitoring] -.->|Monitors| DB[Databricks\nData Source]

    %% Main Data Flow
    DB -->|Data| API

    %% Deployment Environment
    subgraph EKS [AWS EKS Deployment]
        direction LR
        API[FastAPI\nBackend] -->|Data via REST| UI[React\nDashboard]
    end
```

*(Note: The diagram above uses Mermaid syntax. It is structured to ensure no crossed or overlapping lines for clarity. If viewed in a compatible Markdown viewer, it will render as a visual flowchart. This can also be imported directly into a Miro board.)*

## Component Breakdown

The architecture is divided into the following main components, ensuring modularity, scalability, and performance.

### 1. Data Source (Databricks)
*   **What it does:** Databricks acts as the sole data source for the ACOT dashboard. It stores, processes, and serves the necessary data to the backend.
*   **Client Benefit:** Leveraging a single source of truth ensures data consistency and simplifies the data engineering pipeline.

### 2. Backend Services (FastAPI)
*   **What it does:** A secure and highly performant API layer built with FastAPI sits between Databricks and the frontend application. It fetches data from Databricks and delivers it efficiently to the frontend.
*   **Client Benefit:** Acts as a fast, robust gatekeeper. It standardizes how the frontend requests data and provides excellent performance through asynchronous capabilities.

### 3. Frontend Application (React)
*   **What it does:** This is the visible replacement for the ACOT Power BI dashboard. It is a modern, responsive web application built using React that consumes the FastAPI endpoints to display interactive charts and dashboards.
*   **Client Benefit:** A completely custom, branded, and intuitive user interface free from the constraints of standard Power BI.

### 4. Deployment & Orchestration (AWS EKS & Git)
*   **What it does:** The application is containerized and deployed on AWS Elastic Kubernetes Service (EKS). A Git repository provides the source control and handles the Continuous Integration / Continuous Deployment (CI/CD) pipelines to automate releases.
*   **Client Benefit:** EKS provides a highly scalable and resilient hosting environment, while Git CI/CD enables fast, reliable, and automated updates to the platform.

### 5. Monitoring (AWS Airflow)
*   **What it does:** AWS Airflow is utilized for long-running monitoring and orchestration, ensuring the data pipelines and source systems remain healthy and alert teams to any discrepancies.
*   **Client Benefit:** Proactive monitoring guarantees high availability and data reliability, minimizing downtime or stale dashboards.
