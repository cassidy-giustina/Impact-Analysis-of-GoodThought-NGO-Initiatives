# Impact Analysis of GoodThought NGO Initiatives

Welcome to the Projects Data Jupyter Notebook! This notebook provides analysis and insights on assignments, donations, and their impact across different regions. The project leverages SQL queries to explore and visualize key metrics from the underlying database.

## Database Overview
The project uses the following tables:
- **`Assignments`**: Details about each project, including its name, duration, budget, geographical region, and the impact score.
- **`Donations`**: Records of financial contributions, linked to specific donors and assignments.
- **`Donors`**: Information on individuals and organizations that fund GoodThought’s projects.
- **`charging_sessions`**: Data on electric vehicle charging sessions (not directly used in the current analysis).
- **`new_businesses`**: Information about newly founded businesses (not directly used in the current analysis).

## Key Analyses
- **Highest Donation Assignments**: Identifies the top 5 assignments that received the highest total donation amounts, broken down by donor type.
- **Top Regional Impact Assignments**: Finds the assignment with the highest impact score in each region, along with the number of donations received.

## How to Use This Notebook
- **SQL Execution**: The notebook is configured to run pure PostgreSQL queries. 
- **Results**: Results are displayed in interactive tables for easy interpretation.

## Getting Started
1. Review the SQL queries to understand how data is extracted.
2. The results of the queries are stored in `highest_donation_assignments` and `top_regional_impact_assignments`.

## Requirements
- Jupyter Notebook environment
- Access to the provided PostgreSQL database
- SQL (PostgreSQL) kernel or `ipython-sql` extension

## Contact
For questions or contributions, please reach out to the project maintainer.
