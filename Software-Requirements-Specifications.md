# Software Requirements Specifications

### 1. Introduction
### 2. Constrains
### 3. General System Description
### 4. System
### 5. System Architecture design
### 6. Release strategy & environments design
### 7. Functional requirements
### 8. Interface requirements
### 9. Non-functional requirements
### 10. System maintenance and support
### 11. Software modelling
### 12. Use Case and Sequential model
### 13. Class model
### 14. Database modelling
### 15. Software Quality Assurance (SQA) requirements
### 16. Test plan

# 1.0 Introduction

The Software Requirements Specification (SRS) serves as a comprehensive document outlining the specifications, functionality, and quality requirements of the IE Bank Corp's Bank Account Management System. This system aims to provide efficient and secure management of bank accounts, offering a seamless experience to both users and administrators.

## 1.1 Purpose

The primary purpose of this SRS is to establish a clear understanding of the system's requirements, guiding the development process, and ensuring alignment with IE Bank Corp's business objectives. It serves as a reference for all stakeholders, including developers, testers, project managers, and business analysts.

## 1.2 Features and capabilities

The features and capabilities of the system include:
 - get all accounts
 - get accounts by user ID
 - update accounts
 - delete accounts

## 1.3 Objectives

* Show a home page when the user enter to the root URL
* The system is based on a relational database with its account management.
* The application provides a comfortable user experience along with the possibility to add a new field into bank accounts data:country. 
* The users are able to submit the account country when they are creating a new account


## 1.4 Git Workflow Strategy

IE Bank Corp is committed to adopting best practices in software development, fostering collaboration, and ensuring code quality. To achieve these goals, we have chosen the Git Feature Workflow as our version control and collaboration strategy.

### **Git Feature Workflow**

The Git Feature Workflow is designed to streamline the development process by organizing work into feature branches, facilitating code reviews, and ensuring a stable and reliable codebase. This workflow emphasizes code quality, collaboration, and effective release management.

In this workflow:

* Feature branches are used to isolate and develop new features or tasks.
* Pull Requests (PRs) are created for code review and merging.
* Code reviews are conducted to maintain code quality.
* Continuous Integration (CI) automates testing and deployment.
* Releases are prepared systematically to ensure a stable product.

This strategy enhances our development process, promotes efficient collaboration among team members, and ultimately delivers a robust and reliable Bank Account Management System.

# 2. Constrains

Technology required in the environment for the system to work:
* Git
* Node.js
* Python
* Flask
* GitHub
* PostgreSQL database
* Azure Service Principal

# 3. General System Description

a. System

The components of the IE Bank system are:

* Frontend (GitHub Repository: https://github.com/chiaradigii/ie-bank-front)
* Backend (GitHub Repository: https://github.com/chiaradigii/ie-bank-back)
* Infrastructure (GitHub Repository: https://github.com/chiaradigii/ie-bank-infra)

b.1 System Architecture design

The global architecture of the IE Bank system as shown in below diagram:

<img width="658" alt="image" src="https://github.com/chiaradigii/IE-bank-be/assets/77933300/62138d89-501b-4c8d-9d10-71f88e50eae6">

b.2 User Interaction 

![image](https://github.com/chiaradigii/ie-bank-back/assets/77933300/e58cf2b8-e721-4450-b868-6fac17271542)


### Frontend Architecture

The Frontend is responsible for the user interface and interactions. The technology stack for the frontend is:

- Node.js: used for server-side rendering, package management using npm, and for running development servers.
- JavaScript: is the primary programming language used for client-side scripting and interactivity.
- Vue.js: the frontend framework for building dynamic and responsive user interfaces. 

### Backend Architecture

The backend is responsible for handling requests, processing data, and interacting with the database.

The technologies and tools used in the backend development:

- Python: used for server-side scripting and application logic.
- Flask: The web framework for building RESTful API endpoints and handling HTTP requests and responses.
 
c. Release strategy & environment design

The different environments used in the development lifecycle are:

- Local Development Environment: Used by developers for local testing and development.
- UAT Environment: Mimics the Production Environment and is used for user acceptance testing.
- Production Environment: The live environment where the application is accessed by end-users.

The deployment workflow is done using GitHub Actions for automated deployments.

# 4. Functional Requirements


**1. Home Page Display**
* **Requirement ID**: FR-001
* **Description**: The web application must display a home page when users enter the root URL of the current website.
* **Acceptance Criteria**: When users access the root URL, they should be presented with a visually appealing and informative home page that provides an overview of the bank's services and features.

**2. Add 'Country' Field to Bank Accounts**
* **Requirement ID**: FR-002
* **Description**: The web application must allow users to add a new field, 'country,' when creating a new bank account.
* **Acceptance Criteria**:
    - When a user initiates the account creation process, they should see an input field labeled 'Country.'
    - The 'Country' field should be a mandatory field.
    - Users should be able to select their country from a predefined list or enter it manually.
    - The 'Country' field should support auto-suggestions or validation to ensure accurate input.
    - The selected or entered 'Country' value must be associated with the newly created bank account in the database.
    - Upon successful submission, the user should receive a confirmation message, and the account with the 'Country' information should be saved in the system.

**3. View Bank Account Details**
* **Requirement ID**: FR-003
* **Description**: Users should be able to view the details of their bank accounts, including the 'Country' field.
*** Acceptance Criteria**:
   - Users must be able to access a page or screen that displays a list of their bank accounts.
   - Each account entry should include the account number, account type, balance, and the associated 'Country.'
   - Clicking on an account entry should lead to a detailed account view page that provides additional information, including transaction history, account holder details, and other relevant data.

**4. Edit Bank Account Information**
* **Requirement ID**: FR-004
* **Description**: Users should have the ability to edit the information associated with their bank accounts, including the 'Country' field.
* **Acceptance Criteria**:
   - Users should be able to navigate to an edit page or form for a selected bank account.
   - They must be able to modify account details, including the 'Country' field.
   - The changes made should be saved and reflected in the system after the user confirms the update.
   - Proper validation and error handling should be in place to ensure data accuracy.

**5. Delete Bank Account**
* **Requirement ID**: FR-005
* **Description**: Users should have the capability to delete their bank accounts.
* **Acceptance Criteria**:
   - Users should be able to initiate the account deletion process from their account settings or a similar section.
   - The system should prompt users for confirmation before permanently deleting an account.
   - Once confirmed, the account and its associated data, including the 'Country' information, should be removed from the system.

# 5. Interface Requirements

## User Interfaces

**1. Home Page Interface**
* **Description**: The home page serves as the primary interface for users accessing the web application. It provides an overview of the bank's services and features.
* **User Interaction**: Users can navigate through the home page to learn about the bank's offerings, access account-related information, and initiate account-related actions.

**2. Account Creation Interface**
* **Description**: When users create a new bank account, they interact with an interface that includes fields for personal information, account type selection, and the 'Country' field.
* **User Interaction**: Users enter their details, select the account type, and provide the 'Country' information when creating a new bank account.

**3. Account Details Interface**
* **Description**: Users can view their bank account details, including the 'Country' field, through this interface.
* **User Interaction**: Users can access a list of their bank accounts and view individual account details, including transaction history, from this interface.

**4. Account Editing Interface**
* **Description**: Users interact with this interface to edit bank account information, including the 'Country' field.
* **User Interaction**: Users can access an editing form or page for a selected bank account, make modifications, and confirm the changes.

**5. Account Deletion Interface**
* **Description**: This interface allows users to initiate the account deletion process.
* **User Interaction**: Users can request the deletion of a specific bank account, with the system prompting them to confirm the action.

## Hardware Interfaces

**Database Interface**
* **Description**: The software interacts with a database system to store and retrieve bank account information, including the 'Country' field.
* **Interface Details**: The system uses appropriate database connectors and query mechanisms to perform CRUD (Create, Read, Update, Delete) operations on account data in the database.

## Software Interfaces

**Backend API Interface**
* **Description**: The frontend communicates with the backend through RESTful API endpoints to perform actions like creating, updating, and deleting bank accounts.
* **Interface Details**: The frontend sends HTTP requests to specific API endpoints, including data in JSON format, and receives responses for processing. The API should support the required functionalities, including 'Country' data handling.

# 6. Non-Functional Requirements

**1. Performance Requirements:**

a. Responsiveness and Page Load Time:

The web application must provide highly responsive user interactions, ensuring that user actions, such as clicking buttons or navigating between pages, result in immediate visual feedback.
Pages should load within a maximum acceptable time limit of 2 seconds for standard pages and 3 seconds for data-intensive pages.
For actions where users expect an instant response, such as submitting a form or clicking a button, a response time of 0.1 second (100 milliseconds) or less is the target. This means that no special feedback is necessary except to display the result.

b. Concurrency Handling:

The system must efficiently handle a minimum of 500 concurrent user requests during peak usage hours without experiencing performance degradation.
The system should scale horizontally to accommodate additional concurrent users beyond this minimum threshold.

c. API Response Time:

API responses must be delivered with low latency, aiming for an average response time of less than 100 milliseconds.
Even during peak usage, API responses should not exceed an average response time of 300 milliseconds.

**2. Scalability:**

a. Horizontal Scaling:

The application must be designed to scale horizontally to accommodate increased user traffic or additional features in the future.
It should support automatic horizontal scaling to handle at least a 100% increase in concurrent user traffic during peak periods.
Horizontal scaling should be seamless and should not require manual intervention.

b. Load Balancing:

The system should support load balancing strategies for distributing incoming requests evenly across multiple server instances.
Load balancing algorithms should be implemented to ensure that no server becomes overloaded while others are underutilized.
During peak usage, the system should be capable of distributing requests in a manner that maintains an average response time of less than 300 milliseconds.

**3. Security Requirements:**

a. Data Protection:

The application must implement robust security measures to protect user data, including encryption for sensitive information.
Sensitive data, such as user passwords and financial details, should be stored using the strong encryption algorithm AES-256.

b. User Authentication and Authorization:

User authentication and authorization mechanisms should be secure and prevent unauthorized access.
Role-based access control (RBAC) should be implemented to ensure that users can only access data and features appropriate to their roles.

c. Vulnerability Protection:

The system should protect against common web vulnerabilities such as SQL injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).
Regular security assessments and penetration testing should be conducted to identify and mitigate vulnerabilities.


Certainly, here are the refined and more specific versions of the requirements related to security, availability, reliability, usability, maintainability, portability, compliance, monitoring, and testing:

3. Security Requirements:

a. Data Protection:

The application must implement robust security measures to protect user data, including encryption for sensitive information.
Sensitive data, such as user passwords and financial details, should be stored using strong encryption algorithms (e.g., AES-256).
b. User Authentication and Authorization:

User authentication and authorization mechanisms should be secure and prevent unauthorized access.
Role-based access control (RBAC) should be implemented to ensure that users can only access data and features appropriate to their roles.
c. Vulnerability Protection:

The system should protect against common web vulnerabilities such as SQL injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).
Regular security assessments and penetration testing should be conducted to identify and mitigate vulnerabilities.

**4. Availability and Reliability Requirements:**

a. High Availability:

The application should maintain a high level of availability, with planned downtime kept to a minimum for maintenance or updates.
Target availability should be at least 99.9% uptime annually.

b. Failover and Disaster Recovery:

Failover mechanisms should be in place to ensure uninterrupted service in case of server or infrastructure failures.
Comprehensive disaster recovery plans should be documented and tested regularly to recover from catastrophic events.

**5. Usability Requirements:**

a. Intuitive User Interface:

The user interface should be intuitive and user-friendly, catering to users with varying levels of technical expertise.
User feedback and usability testing should be conducted to optimize the interface.

b. Accessibility Compliance:

Accessibility guidelines, such as Web Content Accessibility Guidelines (WCAG), should be followed to ensure usability for individuals with disabilities.
The application should support assistive technologies and provide alternative text for non-text content.

**6. Maintainability and Portability Requirements:**

a. Codebase Maintainability:

The codebase should be well-structured and maintainable, following coding standards and best practices.
Code reviews and automated code quality checks should be conducted regularly.

b. Comprehensive Documentation:

Documentation should be provided for developers to facilitate future maintenance and updates.
Documentation should cover code structure, APIs, configuration, and deployment procedures.

c. Cross-Browser Compatibility:

The application should be designed to be portable across different web browsers (Chrome, Firefox, Edge) and operating systems (Windows, macOS).
Compatibility testing should be performed on major browser versions.

**7. Compliance and Standards Requirements:**

a. Regulatory Compliance:

The application should adhere to industry standards and regulations, including data protection and privacy laws where applicable.
Compliance checks and audits should be conducted every 3 months.

**8. Monitoring and Logging Requirements:**

a. Comprehensive Logging:

The system should implement comprehensive logging and monitoring capabilities to track application health, performance, and security.
Logs should capture relevant events, errors, and security incidents.

b. Integration with Monitoring Tools:

The application should integrate with monitoring tools like Azure Application Insights to provide real-time insights into application behavior.

**9. Testing:**

Thorough testing procedures, including unit tests and functional tests, should be in place to ensure the stability and reliability of the software.
Test coverage should target critical paths and user interactions.

**10. System Maintenance and Support**

a. Dedicated Support Team:

A dedicated support team or process should be in place to promptly address user inquiries, issues, and requests.
Support staff should be accessible through multiple channels, including email, chat, and a dedicated support portal.

b. Performance Metrics:

The system should continuously monitor key performance metrics, including but not limited to:
Response time for user interactions.
Server resource utilization (CPU, memory, disk).
Database query execution times.
Network latency.
Error rates and error types.

c. Immediate Alerting for Critical Incidents:

Real-time monitoring systems should be configured to detect critical incidents based on predefined thresholds for performance metrics.
In the event of a critical incident, alerts should be triggered instantly, with no more than a one-minute delay, to ensure rapid response and issue resolution.

d. Escalation Procedures:

Escalation procedures should be established to address incidents that are not resolved within defined timeframes.
In case of unresolved critical incidents, the alerting system should automatically escalate notifications to designated personnel or teams.

e. Alerting Channels:

Alerts should be delivered through multiple channels to ensure timely notifications, including email, SMS, and dedicated alerting tools.

f. Monitoring Tools:

The system should employ industry-standard monitoring tools (e.g., Prometheus, Grafana) to collect, analyze, and visualize performance metrics.
Monitoring dashboards should be available to authorized personnel for real-time visibility into system health.

g. Response Time Objectives (RTOs):

Response time objectives (RTOs) should be defined for different types of incidents, specifying the maximum allowable response time for each severity level.

h. Incident Logging and Reporting:

All incidents, alerts, and responses should be logged for auditing and analysis purposes.
Incident reports should be generated automatically and made available to stakeholders.

**11. Version Control System Requirements:**

i. Git Usage:

The primary version control system shall be Git for managing source code and related assets.

ii. Branching and Merging:

Clear branching and merging strategies shall be defined and documented to govern the development process.
A main development branch 'main' shall serve as the baseline for ongoing development.
Feature branches shall be created for each new feature or bug fix and shall have a naming convention that reflects their purpose (e.g., 'feature/my-feature').
Pull requests or merge requests (PRs/MRs) shall be used for code reviews and collaboration.
The criteria for merging code from feature branches to the main development branch shall be well-defined, including code review and testing requirements.

iii. Commit Conventions:

Standardized commit message format shall be followed to provide clear change information. Commit messages should reference relevant issue or feature tracking IDs.

iv. Code Quality Metrics:

Code reviews shall be mandatory for all code changes, including bug fixes and new features.
Code quality metrics (e.g., code coverage, code style compliance) shall be measured and reported as part of the CI/CD pipeline

v. Documentation:
- Documentation for version control procedures shall be maintained and accessible to the team.

# 7. Software Modeling

## 7.1 Use Case Sequential Model

| Use Case Name | Create Bank Account |
| ------------- | ------------- |
| Summary   | Users can create a new bank account, providing personal information, selecting an account type, and specifying the 'Country' field. |
| Basic Flow | 1. User initiates the process of creating a new account by clicking "Create Account" button
|            | 2. The user inputs fills out the account creation form
|            | 3. The system validates the input data for completeness
|            | 4. The user submits the completed account creation form      
|            | 5. The system validates and verifies the submitted data, ensuring that it meets all requirements and constraints.
|            | 6. The system creates a new bank account using the validated user input and confirms successful creation of the bank account
|            | 7. the system stores all userinformation|
| Alternative Flow | Step 4: if validation fails the system displays error messages related to the validation issues.

| Use Case Name | View Bank Account Details |
| ------------- | ------------- |
| Summary   | Users can view details of their bank accounts, including transaction history and account holder information. |
| Basic Flow | 1. User initiates the process of viewing a bank account by clicking "Account Details" button
|            | 2. The system retrieves and displays the detailed information for the selected bank account, including transaction history and account holder information.
|            | 3. While viewing the bank account details, the user may choose to access the transaction history for that account by clicking the "Transaction history" button|            
| Alternative Flow | Step 4: If there are no transactions associated with the selected bank account, the system should provide a message indicating that there are no transactions to display.


| Use Case Name | Edit Bank Account Information |
| ------------- | ------------- |
| Summary   | Users can edit their bank account information |
| Basic Flow | 1. The user initiates the process of editing bank account details by navigating to the "Edit Account" button
|            | 2. The system loads the edit page/form with the current account details pre-populated
|            | 3. he user makes changes to the account details, including the 'Country' field if needed. 
|            | 4. The user confirms that they want to save the edited account details.
|            | 5.  The system validates and verifies the edited data to ensure it is valid and meets all requirements.
|            | 6. If the edited data passes validation, the system updates the bank account details.
| Alternative Flow | Step 4: If validation fails, the system displays error messages related to the validation issues, prompting the user to correct the data. |

| Use Case Name | Delete Bank Account |
| ------------- | ------------- |
| Summary   | Users can request the deletion of a bank account. |
| Basic Flow | 1. User navigates to the "Delete Account" section.
|            | 2. System prompts user for confirmation.
|            | 3.  User confirms deletion.
|            | 4. System deletes the bank account.
|            | 5.  User is returned to the main interface.

## 7.1 Class Model

![Untitled Diagram drawio-2](https://github.com/chiaradigii/IE-bank-be/assets/77933300/c2debf35-239f-468a-a69d-0cd50dd3c7a2)


**Class Descriptions:**

* User: Represents a registered user of the system.
    - Attributes: userID, username, email, password
    - Methods: createBankAccount
* BankAccount: Represents a user's bank account.
    - Attributes: accountNumber, accountType, balance, country
    - Methods: deposit, withdraw
* Transaction: Represents a financial transaction associated with a bank account.
    - Attributes: transactionID, date, amount, description

* Associations:
   - User is associated with multiple BankAccount instances, indicating that a user can have multiple bank accounts.
   - BankAccount is associated with multiple Transaction instances, indicating that a BankAccount can have multiple transactions

## 7.1 Database Model

Entity-Relationship Diagram (ERD)

Below is a simplified Entity-Relationship Diagram (ERD) representing the core entities and their relationships within the database for your software:

![Untitled Diagram drawio-3](https://github.com/chiaradigii/IE-bank-be/assets/77933300/70a5a219-202f-4595-a837-2b2b0d6a7c28)

## 8. Software Quality Assurance (SQA) Requirements

### 8.1. Test Plan

**Objective:**
The primary objective of the test plan is to ensure the quality, functionality, and reliability of the bank account management system. It outlines the testing approach, strategies, and resources required for effective testing.

**Testing Phases:**
The testing process will encompass the following phases:

**1. Unit Testing:**
* **Objective**: To verify the correctness of individual components and functions within the software.
* **Scope**: Backend API code.
* **Testing Tools**: Python testing frameworks (e.g., pytest).

**Objective**: Verify the correctness of individual components and functions within the software. It should perform an automated testing of all the Individual functions, methods, and modules based on requirements and design documents, evaluating different scenarios.
**Scope**: Backend API code.
**Testing Tools**: Python testing framework pytest
Documentation: Test results and coverage reports are generated and stored.

**2. Functional Testing:**

**Objective**: Validate that the software functions as expected and meets specified requirements. Features and functionalities based on requirements and design documents should be tested.
**Scope**: End-to-end testing of system functionalities.
**Where to Test:** Staging and UAT environments.
**Who Tests:** QA team, developers, and business analysts.
**Test Schedule:** Continuous testing during development and pre-release. Periodic regression testing with each release.
**Documentation**: Test cases, test results, and issue reports are documented and tracked.

**3. Integration Testing:**
* **Objective**: To assess the interactions between different system components, ensuring they work cohesively. Interactions and data flows between system components based on requirements and design documents should be tested
* **Scope**: Testing interactions between frontend, backend, and database.
* **Testing Tools**: Tools for simulating API calls and database interactions.
**Where to Test**: Staging environment.
**Who Tests: **Integration testing team, developers, and system architects.
**Test Schedule:** Integration testing cycles during development and pre-release and after significant code changes or updates.
**Documentation**: Detailed test cases, logs of interactions, and integration test reports are maintained.

**4. User Acceptance Testing (UAT):**
* **Objective**: To allow business analysts and users to validate the application's functionality and usability. Real-world usage scenarios based on business requirements and user stories.
* **Scope**: End-to-end testing with real users simulating real-world scenarios.
* **Testing Tools:** Manual testing by business analysts and users.
**How to Test**: Manual testing, user feedback, and validation against acceptance criteria.
**Where to Test**: Dedicated UAT environment mimicking production..
**Who Tests**: Business analysts, end-users, and UAT coordinators.
**Test Schedule**: UAT cycles planned before production releases.
**Documentation**: UAT test scripts, user feedback reports, and UAT summary reports are documented.

**Test Environment:**

* **Development Environment**: Local development environments for developers.
* **Staging Environment**: For integration testing.
* **User Acceptance Testing (UAT) Environment:** To mimic the production environment for UAT.

### 8.2. SDLC: Software Development Lifecycle

The Software Development Lifecycle (SDLC) adopted by IE Bank Corp is a systematic approach to software development that encompasses planning, design, development, testing, deployment, and maintenance phases. Central to our SDLC is the use of the **Git Feature Workflow **as the version control and collaboration strategy. This workflow ensures a structured and efficient development process, enhancing code quality, collaboration, and release management.

## Git Feature Workflow
The Git Feature Workflow is a key component of our SDLC, providing a framework for managing code changes and facilitating collaborative development efforts. This workflow is integral to our development process, and all team members are expected to adhere to its principles and practices. Below are the key aspects of the Git Feature Workflow:

### **1. Branch Management**

Main Branch (main): Represents the stable production-ready code.
Feature Branches: Created for each new feature, task, or bug fix, named descriptively.

**### 2. Pull Requests (PRs)**

All code changes are made in feature branches.
PRs are created to merge feature branches into the main branch.
Code reviews are required for PR approval.

**### 3. Code Reviews**

PRs undergo thorough code reviews to ensure quality and consistency.
Reviewers provide feedback and approve PRs before merging.

**### 4. Continuous Integration (CI)**

CI/CD pipelines automate testing and deployment processes.
Automated tests are run on feature branches to catch issues early.

**### 5. Release Management**

Release branches may be created for final testing and versioning.
Releases are systematically prepared and deployed to ensure stability.

