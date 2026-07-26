# Responsibility Matrix (RACI)

The RACI matrix outlines the level of involvement for each role during critical project activities.

## Legend

*   **R** = Responsible (performs the work)
*   **A** = Accountable (owns the outcome)
*   **C** = Consulted (provides input)
*   **I** = Informed (kept updated)

## RACI Table

| Activity | Client | Team Lead | Data Eng. | API Team | React | UI/UX | QA | Power BI SME | Governance |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Requirements** | A | R | C | C | C | C | C | R | C |
| **Source Analysis** | C | A | R | C | C | - | - | R | C |
| **Data Modeling** | C | A | R | C | - | - | - | C | C |
| **ETL Development** | - | A | R | C | - | - | C | C | C |
| **API Development** | - | A | C | R | C | - | C | - | C |
| **UI Design** | C | A | - | - | C | R | C | C | - |
| **React Development**| - | A | - | C | R | C | C | - | - |
| **Testing** | C | A | C | C | C | C | R | C | C |
| **UAT** | A | R | C | C | C | C | R | R | - |
| **Deployment** | - | A | C | C | C | - | C | - | C |
