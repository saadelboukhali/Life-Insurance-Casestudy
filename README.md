# Life Insurance Application – Business Process Transformation

## Overview
This project documents the **As-Is and To-Be business processes** for a Life Insurance Application system.  
The goal is to **digitalize the current manual process**, reducing errors, improving efficiency, and providing a better experience for customers (CLU members) and underwriters.
CLU is a life insurance company.

---

## As-Is Business Process
The current process involves several manual steps:

1. Fill out a paper application.  
2. Insurance Agent submits the paper application to the insurance company.  
3. Imaging team scans the paper application into an image.  
4. Data entry personnel manually enter the application into the internal system.  
5. Underwriter reviews the application and either approves or rejects it.  
6. Fulfillment team prints the results and mails them to the applicant.  

**Problems with the current process:**
- Manual processes are time-consuming.  
- Insurance agents take a 25% cut of the premium.  
- High risk of data entry errors.  
- Printing and mailing costs add expenses.  

---

## To-Be Business Process
The proposed process introduces a **customer-facing website** for CLU members:

1. CLU member submits an application via the website.  
2. Insurance Agent submits any additional paper documents to the insurance company.  
3. Imaging team scans any paper documents into an image.  
4. Data entry personnel enter scanned data into the internal system (only for non-digital documents).  
5. Underwriter reviews the application and approves/rejects it.  
6. Fulfillment team prints and mails results. Additionally, results are **emailed to the applicant**, reducing delays and costs.  

---

## Business Requirements Document (BRD)

### 1. Current Business Problems
- **Manual Processes:** Filling applications, scanning, data entry, printing, and mailing are slow.  
- **Agent Commissions:** 25% of premium goes to agents.  
- **Data Errors:** Mistakes from manual data entry.  
- **Operational Costs:** Expenses from printing and mailing results.  

### 2. Proposed Solution
- Implement a **customer-facing website** for CLU members to:
  - Submit applications digitally.  
  - Track application status.  
  - Pay insurance premiums online.  

### 3. Systems Impacted
- New customer-facing website.  
- Internal system used by underwriters.  

### 4. Assumptions / Dependencies
- None identified.  

### 5. Business Requirements

#### 5.1 Digital Profile Management
- User registration, login, password change, and retrieval.  

#### 5.2 Application Management
- Apply for life insurance.  
- View application status.  
- Cancel an application.  

#### 5.3 Account Management
- Pay premium online.  
- Update address/contact info.  
- View payment history.  

#### 5.4 Beneficiary Management
- Add, remove, or edit beneficiaries.  

#### 5.5 Updates to Internal System
- Underwriter receives applications directly from website.  
- Notify applicant of results via email.  

#### 5.6 Remove Capabilities from Internal System
- Remove scanning of paper applications.  
- Remove manual creation of internal applications.  

---

## Goals of the Transformation
- **Reduce manual work** and errors.  
- **Enhance customer experience** by allowing online submission and tracking.  
- **Decrease operational costs** for scanning, printing, and mailing.  
- **Streamline underwriter workflow** with digital submissions.  
This project is licensed under the MIT License.

