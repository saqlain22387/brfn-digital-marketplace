# UFCFTR-30-3 Enterprise Systems - Final Task 1 Submission

## Use Case
**Use Case 1:** Producer Product Listing and Inventory Management

## Project Overview
This repository contains the complete final submission for Task 1. The project demonstrates the full progression from socio-technical strategic analysis to fully executable Camunda process automation, featuring advanced enterprise patterns such as DMN Decision Tables, Parallel Gateways, Timer Boundary Events, and an external Node.js task worker.

## 🚀 Key Enterprise Features

### 1. Strategic Enterprise Architecture (Saqlain)
*   **6 Distinct Pools:** Producer, Marketplace Platform, Verification Service, Customer, Payment Gateway, and Email Notification Service.
*   **Full Customer Lifecycle:** Includes both the initial purchase flow and a **Post-Delivery Return/Refund flow**. Customers can request a return, which triggers the Marketplace to Approve an RMA and the Payment Gateway to process a refund.
*   **Data Flow:** Data Objects (`Product Data` -> `Verified Catalog`) show information transformation.
*   **Abstraction:** A Collapsed Sub-Process is used for Listing Management to maintain executive-level readability.

### 2. Operational Automation & Code (Azan)
*   **Product Listing Process:** Features a Parallel Gateway (for concurrent email notifications) and a 10-second Timer Boundary Event. If the external verification API times out, the process gracefully routes to an Admin Manual Review task.
*   **Inventory Management Process:** Utilizes a **DMN Decision Table** (`stock-decision`) to externalize business rules. Based on the `newQuantity` input, the system automatically routes to 'Set Product Available' or 'Set Product Unavailable'.
*   **Node.js Worker:** A custom external task worker built with `@camunda8/sdk` handling both `verify-certification` and `update-inventory` topics.

### 3. Socio-Technical & Compliance (Faizan, Umiar, Hanan)
*   **i* Models:** SD and SR models mapping stakeholder dependencies and softgoal tensions.
*   **Traceability Matrix:** Proves every strategic goal maps to a specific operational task.
*   **LESP Analysis:** Covers GDPR compliance, Consumer Rights (for refunds), and Food Safety ethics.

## 📂 Repository Structure
*   📁 **`/models`**: Contains all Strategic and Operational BPMN files (`.bpmn`) and the DMN Decision Table (`.dmn`).
    *   📁 **`/models/forms`**: Contains all linked Camunda Forms (`.form`).
*   📁 **`/worker`**: Contains the Node.js external task worker code (`worker.js`, `package.json`).
*   📁 **`/docs`**: Contains the LESP analysis, Traceability Matrix, and Product Backlog.
*   📄 **`Evidence.md`**: Contains screenshots of our Kanban board, worker terminal execution, and Camunda Operate dashboard.
*   📄 **`SD model.png` / `SR model.png`**: Socio-technical i* models.

## 🛠️ How to Run the Project
### 1. Start the Camunda Engine
1. Open a terminal and navigate to your Camunda folder.
2. Start the engine: `.\c8run.exe start`
3. Wait for Operate to open in your browser (`localhost:8080`).

### 2. Start the External Worker
1. Open a new terminal and navigate to the `/worker` folder.
2. Install dependencies: `npm install`
3. Start the worker: `node worker.js`
4. You should see: `"Workers started! Listening for 'verify-certification' and 'update-inventory' tasks..."`

### 3. Deploy and Run
1. Open **Camunda Modeler**.
2. Click **Deploy** and ensure all `.bpmn`, `.dmn`, and `.form` files are checked.
3. Click **Run** to start a process instance.

*(Note: Due to a known authorization bug in the Camunda 8.10 Alpha Tasklist UI, tasks may not render for the demo user. The system logic is fully proven via Camunda Operate and the Worker logs).*

## 👥 Team & Contributions
*   **Saqlain:** Strategic BPMN & Enterprise Architecture
*   **Azan:** Operational BPMN, DMN, Camunda Forms & Node.js Worker
*   **Faizan:** i* Socio-Technical Models
*   **Umiar:** Traceability Matrix & Acceptance Criteria
*   **Hanan:** LESP Analysis & Risk Mitigation
