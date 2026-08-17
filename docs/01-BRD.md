# Business Requirements Document (BRD)

---

## Project Information

| Field | Value |
|-------|-------|
| Project Name | Singapore HDB Resale Analytics & Market Intelligence Platform |
| Document | Business Requirements Document (BRD) |
| Version | 1.0 |
| Status | Draft |
| Prepared By | Business Analyst |
| Date | August 2026 |

---


# 6. Assumptions

The following assumptions have been made for Phase 1:

- Official Singapore government datasets will remain publicly accessible.
- Required HDB resale transaction data will be available in a machine-readable format.
- Data will contain sufficient information for transaction and price analysis.
- MRT, school, park, and other reference data will be available from appropriate public sources.
- Users will access the platform using a modern web browser.
- The platform will initially support the English language.
- The initial release will be a web application rather than a native mobile application.
- Users will have an internet connection when accessing the platform.






# 1. Business Problem Statement

Currently, information related to Singapore HDB resale transactions is available across multiple public datasets and websites. Buyers, sellers, and analysts often need to search different sources to compare property prices, nearby MRT stations, schools, and other amenities.

There is no single platform that combines this information into an easy-to-use application with search, analytics, maps, and reports.

The goal of this project is to build a centralized web application that helps users make informed decisions using official Singapore government datasets.

..........



# 2. Business Objectives

The objectives of this project are:

- Build a centralized platform for Singapore HDB resale analytics.
- Provide users with accurate and up-to-date resale transaction information.
- Enable advanced search and filtering of HDB resale data.
- Help buyers and sellers make informed decisions using market trends.
- Display nearby amenities such as MRT stations, schools, parks, and shopping centres.
- Provide interactive dashboards, charts, and maps.
- Support future enhancements such as AI-based price prediction and recommendations.



# 3. Project Scope

## In Scope

The Phase 1 release of the system will include:

- Search HDB resale transactions.
- View historical resale prices.
- Display property details.
- Compare HDB towns and resale trends.
- Display nearby MRT stations.
- Display nearby schools, parks and shopping centres.
- Interactive dashboard with charts and analytics.
- Interactive map showing HDB locations.
- Export reports in PDF and CSV formats.
- User login and favourite properties.
- Automatic import of official Singapore government datasets.

## Out of Scope

The following features are not included in Phase 1:

- Private property transactions.
- Rental property information.
- Home loan or mortgage processing.
- Property purchase transactions.
- Mobile application (Android/iOS).
- AI price prediction.
- AI chatbot.





# 4. Stakeholders

| Stakeholder | Role | Responsibility |
|-------------|------|----------------|
| Client | Project Sponsor | Provides funding, defines business goals, approves the project. |
| Product Owner | Business Representative | Prioritizes features and approves completed work. |
| Business Analyst | Requirements Analyst | Gathers, analyzes, and documents business requirements. |
| Solution Architect | Technical Lead | Designs the overall system architecture and technology stack. |
| UI/UX Designer | Designer | Designs the application's user interface and user experience. |
| Frontend Developer | Developer | Builds the user interface using React. |
| Backend Developer | Developer | Develops APIs, business logic, and integrations using FastAPI. |
| Database Administrator (DBA) | Database Specialist | Designs and manages the PostgreSQL database. |
| QA Engineer | Tester | Creates test cases, executes testing, and reports defects. |
| DevOps Engineer | Infrastructure Engineer | Manages CI/CD pipelines, Docker, deployment, and monitoring. |
| End Users | Users | Buyers, sellers, analysts, and administrators who use the application. |




# 5. Business Requirements

| ID | Business Requirement |
|----|----------------------|
| BR-001 | The system shall allow users to search HDB resale transactions using filters such as town, block, street, flat type, price range, floor area, and lease year. |
| BR-002 | The system shall display detailed property information, including historical resale prices and transaction history. |
| BR-003 | The system shall display nearby MRT stations, schools, parks, and shopping centres for each property. |
| BR-004 | The system shall provide interactive dashboards with charts showing price trends, sales volume, and market statistics. |
| BR-005 | The system shall allow users to compare HDB towns based on resale prices and market trends. |
| BR-006 | The system shall provide an interactive map showing HDB blocks and nearby amenities. |
| BR-007 | The system shall allow registered users to save favourite properties and saved searches. |
| BR-008 | The system shall generate downloadable reports in PDF and CSV formats. |
| BR-009 | The system shall automatically import and update official Singapore government datasets on a scheduled basis. |
| BR-010 | The system shall provide secure login and role-based access for administrators and registered users. |




# 7. Constraints

The project will operate under the following constraints:

- The platform will primarily use publicly available Singapore government datasets.
- The accuracy of analytics will depend on the quality and availability of source data.
- Changes to government dataset structures may require changes to the data import process.
- The project will initially focus only on HDB resale transactions.
- Private property and rental market data are excluded from Phase 1.
- The initial system will be designed as a web application.
- The project must comply with applicable data usage and licensing requirements.
- Development resources and project budget may limit the number of features delivered in Phase 1.





# 8. Business Rules

- Only valid HDB resale transaction records shall be included in market analytics.
- Cancelled or invalid transactions shall not be included in published analytics.
- Transaction prices shall be represented in Singapore Dollars (SGD).
- Historical transaction records shall not be modified unless the source data provides a correction.
- Users shall only be able to access features permitted by their assigned role.
- Administrative functions shall be restricted to authorized administrators.
- Analytics shall be based on the available transaction data and shall not be represented as guaranteed property valuations.
- Data source and data refresh information shall be maintained for transparency.







# 9. User Groups

## 9.1 Public User

A public user can:

- Search HDB resale transactions.
- View market information.
- View price trends.
- Explore the interactive map.
- Compare areas.

## 9.2 Registered User

A registered user can:

- Perform all public-user activities.
- Save favourite properties.
- Save searches.
- Access personalized features.

## 9.3 Analyst

An analyst can:

- Perform advanced market analysis.
- Compare areas.
- Generate detailed reports.
- Analyze historical trends.

## 9.4 Administrator

An administrator can:

- Manage users.
- Manage system configuration.
- Monitor data imports.
- View audit logs.
- Monitor system status.



# 10. High-Level Business Process

The high-level business process is:

1. Official government datasets are obtained from approved public sources.
2. The system validates and processes the data.
3. Valid data is stored in the application database.
4. Users access the platform through a web browser.
5. Users search and filter HDB resale transactions.
6. The system retrieves matching transaction records.
7. The system calculates relevant market statistics.
8. Users view results through tables, charts, and maps.
9. Users can compare areas and properties.
10. Registered users can save searches and favourite properties.
11. Users can generate reports based on available data.




# 11. Business Reporting Requirements

The platform shall provide reports that may include:

- HDB resale transaction summaries.
- Average resale prices.
- Median resale prices.
- Transaction volume.
- Price trends over time.
- Town-level comparisons.
- Flat-type analysis.
- Property transaction history.
- Nearby amenity information.

Reports should be available for download in supported formats such as CSV and PDF.





# 12. Success Criteria

The Phase 1 project will be considered successful when:

- Users can successfully search HDB resale transactions.
- Users can filter transactions using supported criteria.
- Users can view transaction and property information.
- Users can view historical price trends.
- Users can compare HDB towns.
- Users can view HDB locations and nearby amenities on a map.
- Official source data can be imported successfully.
- Users can generate supported reports.
- Registered users can save favourites and searches.
- Administrators can manage users and monitor data imports.
- The system meets agreed performance and security requirements.
- The Product Owner and client approve the Phase 1 release.




# 13. Risks

| Risk ID | Risk | Impact | Mitigation |
|---------|------|--------|------------|
| R-001 | Government dataset format changes | High | Implement validation and flexible ETL processing. |
| R-002 | Missing or incomplete source data | High | Implement data quality checks and reporting. |
| R-003 | Large transaction volume affects performance | High | Use database indexing, optimized queries, and caching where required. |
| R-004 | External data sources become unavailable | Medium | Monitor source availability and maintain appropriate fallback procedures. |
| R-005 | GIS data is inaccurate or incomplete | Medium | Validate geographical reference data before publishing. |
| R-006 | Scope increases during development | High | Use formal change-request and prioritization processes. |
| R-007 | Security vulnerabilities | High | Apply secure coding practices and security testing. |
| R-008 | Project delivery delays | Medium | Use Agile sprint planning and regular progress reviews. |




# 14. Dependencies

The project depends on:

- Availability of official HDB resale transaction datasets.
- Availability of relevant geographical and reference datasets.
- Availability of required cloud infrastructure.
- Availability of development, QA, and deployment resources.
- Availability of mapping services or geographical datasets required by the platform.
- Approval of requirements and designs by the Product Owner.
- Successful completion of data integration activities.






# 15. Phase 1 Deliverables

The Phase 1 project is expected to deliver:

- Web-based HDB resale analytics platform.
- User authentication and authorization.
- HDB resale transaction search.
- Property and transaction details.
- Market analytics dashboard.
- Price trend analysis.
- HDB town comparison.
- Interactive geographical map.
- Nearby MRT, school, park, and shopping-centre information.
- Favourite properties.
- Saved searches.
- Report generation.
- Automated data import process.
- Administrative functions.
- Application documentation.
- Test documentation.
- Deployment documentation.




# 16. Future Phase Opportunities

The following features may be considered after Phase 1:

- AI-based HDB price prediction.
- AI-powered property recommendations.
- Natural language search.
- AI chatbot.
- Personalized market alerts.
- Email notifications.
- Mobile application.
- Private property analytics.
- Rental market analytics.
- Advanced investment analysis.
- Predictive market forecasting.



# 17. BRD Approval

The Business Requirements Document shall be reviewed by the Product Owner and relevant stakeholders.

Approval indicates that the business requirements and Phase 1 scope have been reviewed and agreed upon and that the project may proceed to detailed software requirements and system design.


| Role | Name | Status | Date |
|------|------|--------|------|
| Business Analyst | Project Team | Approved | August 2026 |
| Product Owner | Simulated | Approved | August 2026 |
| Client / Sponsor | Simulated | Approved | August 2026 |


> **Note:** This project is a portfolio project. Stakeholder approval is simulated for the purpose of demonstrating a complete software development lifecycle.
