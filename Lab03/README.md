# Software Engineering Lab 3: Component Modelling & Architectural Pattern Selection

**Scenario:** Self-Service Coffee Kiosk System  
**Selected Architectural Style:** 3-Tier Layered Architecture (Presentation, Business, Data)

---

## 📌 Deliverables Overview

This directory contains the complete set of required deliverables for **SE Lab 3**:

| Deliverable | File Name | Format | Description |
| :--- | :--- | :--- | :--- |
| **Component Diagram (Image)** | [`Self_Service_Coffee_Kiosk_Component_Diagram.png`](./Self_Service_Coffee_Kiosk_Component_Diagram.png) | PNG (High-Res) | UML 2.0 component diagram with 5 components, 4 ball-and-socket interfaces, and layers. |
| **Component Diagram (PDF)** | [`Self_Service_Coffee_Kiosk_Component_Diagram.pdf`](./Self_Service_Coffee_Kiosk_Component_Diagram.pdf) | PDF (Vector) | Print-ready PDF export of the UML component diagram. |
| **Component Diagram (Draw.io)** | [`Self_Service_Coffee_Kiosk_Component_Diagram.drawio`](./Self_Service_Coffee_Kiosk_Component_Diagram.drawio) | Draw.io XML | Directly openable & editable in [draw.io / diagrams.net](https://app.diagrams.net). |
| **Component Diagram (SVG)** | [`Self_Service_Coffee_Kiosk_Component_Diagram.svg`](./Self_Service_Coffee_Kiosk_Component_Diagram.svg) | SVG Source | Scalable vector graphic for web and documentation rendering. |
| **Written Justification (Word)** | [`Lab3_Architectural_Justification.docx`](./Lab3_Architectural_Justification.docx) | Word (.docx) | Required 1-page Word document following the exact mandated structure. |
| **Written Justification (PDF)** | [`Lab3_Architectural_Justification.pdf`](./Lab3_Architectural_Justification.pdf) | PDF (1-page) | Clean 1-page PDF export of the architectural justification. |
| **Complete Lab Report (PDF)** | [`Lab3_Complete_Report.pdf`](./Lab3_Complete_Report.pdf) | PDF Report | Multi-page comprehensive lab report covering Steps 1 through 6. |

---

## 📊 UML 2.0 Component Diagram Preview

![Self-Service Coffee Kiosk Component Diagram](./Self_Service_Coffee_Kiosk_Component_Diagram.png)

---

## 📝 Step-by-Step Lab Execution & Analysis

### Step 1: Scenario Review & Requirements Engineering

#### System Context
Designing the software architecture for an autonomous **Self-Service Coffee Kiosk System** situated in a busy café. The system serves walk-up customers, managing the entire transaction flow from drink customization to physical receipt printing.

#### Functional Requirements (FR)
- **FR1 (Drink Selection):** Select from 3 coffee types: Espresso, Americano, Latte.
- **FR2 (Size Customization):** Select from 2 drink sizes: Small, Large.
- **FR3 (Payment Processing):** Process credit card payments only (EMV chip, magnetic stripe, NFC contactless) with external banking authorization.
- **FR4 (Receipt Generation):** Print an itemized thermal receipt detailing Order ID, Timestamp, Drink Type, Size, Price, Tax, and Card Authorization Code.
- **FR5 (Order Lifecycle Management):** Track and transition order states (Initialized → Customizing → Pending Payment → Paid → Dispensing → Receipt Issued).

#### Technical Constraints & Hardware Peripherals
- **Touchscreen Interface:** Must provide immediate tactile feedback and high-contrast visuals for walk-up users.
- **Thermal Receipt Printer:** Physical device connected via USB/serial bus using ESC/POS driver commands.
- **Menu & Pricing Storage:** Persistent storage for beverage catalog, size price modifiers, tax rates, and transaction audit trails.

#### Non-Functional Requirements & Challenges
- **Performance:** Sub-100ms UI touch response; entire ordering process completed within 30 seconds to prevent café queue congestion.
- **Usability:** Intuitive, self-explanatory kiosk interface for public walk-up customers with varied technical literacy.
- **Security & PCI-DSS Compliance:** Cardholder data must never be stored locally; payment workflows must be isolated from the public touchscreen UI.
- **Reliability:** Isolated peripheral drivers; a paper jam or out-of-paper event must not crash the ordering system.

---

### Step 2: Architectural Style Analysis

| Architectural Pattern | Structural Organization | Strengths | Weaknesses | Applicability to Kiosk |
| :--- | :--- | :--- | :--- | :--- |
| **Layered Architecture (3-Tier)** | Horizontal layers: Presentation, Business Logic, and Data Layer. | • Clear separation of concerns<br>• Isolated hardware driver layers<br>• High local reliability<br>• Sub-millisecond IPC performance | • Monolithic packaging<br>• Layers cannot scale horizontally independently | **Optimal Choice (Selected)**: Perfect fit for a standalone embedded kiosk appliance with dedicated hardware peripherals. |
| **Microservices Architecture** | Collection of small, polyglot services communicating over HTTP/gRPC. | • Independent service scaling<br>• Technology diversity<br>• Independent deployment | • High operational complexity<br>• Inter-service network latency<br>• Resource-heavy on terminal hardware<br>• Distributed transaction complexity | **Inappropriate**: Massive overkill for a single terminal; introduces network latency that degrades touch interaction. |
| **Client-Server Architecture** | Central server hosting business rules and DB; kiosk acts as client. | • Centralized menu/pricing sync across café chains<br>• Unified analytics | • Single point of failure during internet outages<br>• External latency slows customer checkout<br>• Hardware drivers still require local code | **Inadequate for Core Kiosk**: Network drop would shut down kiosk; kiosk must execute order and hardware tasks locally. |

---

### Step 3: Architecture Selection & Component Identification

**Selected Architecture:** 3-Tier Layered Architecture  

The five modular components identified across the three layers are:

1. **Order Manager Component** *(Given — Business Layer)*
   - Orchestrates the customer order lifecycle.
   - Validates beverage combinations and size options.
   - Calculates item subtotals, applicable taxes, and total amounts.
   - Coordinates with `Payment Service Component` and triggers `Receipt Printer Component`.
2. **Payment Service Component** *(Given — Business Layer)*
   - Encapsulates secure credit card transaction processing.
   - Interfaces directly with the EMV card reader hardware and external acquirer gateway.
   - Tokenizes sensitive cardholder credentials in compliance with PCI-DSS standards.
3. **User Interface Component** *(Identified #3 — Presentation Layer)*
   - Manages the touchscreen display presentation and event handling.
   - Guides customer through drink selection (Espresso, Americano, Latte) and size choices (Small, Large).
   - Displays real-time order summary, total price, and payment prompts.
4. **Receipt Printer Component** *(Identified #4 — Business / Hardware Layer)*
   - Manages communication with physical thermal printer via USB/serial ESC-POS protocol.
   - Formats receipt layout (Order ID, timestamp, items, prices, card authorization code).
   - Monitors device hardware status (Paper Low, Paper Out, Paper Jam).
5. **Database Component** *(Identified #5 — Data Layer)*
   - Manages persistent storage for menu catalog, pricing rules, and sales records.
   - Caches static pricing matrices in memory for rapid lookup.
   - Provides relational/file query interface (`IDataAccess`).

---

### Step 4: UML 2.0 Component Diagram & Interface Specifications

#### UML Notation Standards Used
- **Stereotype `«component»`**: Modular, replaceable system unit with implementation details hidden.
- **Provided Interface (Ball / Lollipop `—○`)**: Service exposed by a component to other modules.
- **Required Interface (Socket `—⊂`)**: Service dependency consumed by a component.
- **Assembly Connector (`—○⊂—`)**: Direct binding between a provided ball and a required socket.

#### Interface Specifications

1. **Order Interface (`IOrderPlacement`)**
   - **Provided by:** `Order Manager Component`
   - **Required by:** `User Interface Component`
   - **Key Operations:**
     - `createOrder(): OrderSession`
     - `addItem(coffeeType: String, size: String): Boolean`
     - `cancelOrder(orderId: String): Void`
     - `getOrderSummary(orderId: String): OrderSummaryDTO`
     - `submitOrderForPayment(orderId: String): CheckoutResult`

2. **Payment Interface (`IPaymentService`)**
   - **Provided by:** `Payment Service Component`
   - **Required by:** `Order Manager Component`
   - **Key Operations:**
     - `initiatePayment(orderId: String, amount: Decimal): PaymentSession`
     - `processCardPayment(token: String, amount: Decimal): AuthResult`
     - `getPaymentStatus(transactionId: String): TransactionStatus`

3. **Receipt Interface (`IReceiptPrinter`)**
   - **Provided by:** `Receipt Printer Component`
   - **Required by:** `Order Manager Component`
   - **Key Operations:**
     - `formatReceipt(orderDetails: OrderSummaryDTO): FormattedReceipt`
     - `sendPrintCommand(escPosData: Byte[]): PrintResult`
     - `getHardwareStatus(): DeviceStatus (READY | PAPER_OUT | JAMMED)`

4. **Database Interface (`IDataAccess`)**
   - **Provided by:** `Database Component`
   - **Required by:** `Order Manager Component` & `User Interface Component`
   - **Key Operations:**
     - `getMenuCatalog(): List<CoffeeItem>`
     - `getPrice(coffeeType: String, size: String): Decimal`
     - `saveOrder(orderRecord: OrderEntity): Boolean`

---

### Step 5: Official Written Justification (1-Page Word & PDF Submission)

```text
Architecture Selection: "We chose Layered Architecture for the Self-Service Coffee Kiosk System."

1. Architectural Choice:
We selected the 3-Tier Layered Architecture Pattern, organized logically into three cohesive 
horizontal tiers: the Presentation Layer (Touchscreen User Interface Component), the Business 
Logic Layer (Order Manager Component, Payment Service Component, and Receipt Printer Component), 
and the Data Layer (Database Component for menu catalog, pricing, and transactional audit logs). 
Communication between adjacent layers follows strict interface contracts using UML provided 
and required interface abstractions.

2. Two Specific Scenario-Related Reasons for Selection:
• Hardware Peripheral Decoupling & Maintainability: The coffee kiosk directly interfaces with 
  physical peripherals—specifically a Touchscreen Display, a secure EMV Card Reader, and an 
  ESC/POS Thermal Receipt Printer. The layered style cleanly isolates peripheral driver operations 
  inside specialized components (Receipt Printer Component and User Interface Component) away 
  from core business logic (Order Manager Component). If the café upgrades its printer hardware 
  (e.g., USB to serial) or modifies touch calibration, only the respective peripheral adapter 
  requires maintenance, ensuring zero disruption to pricing, order state, or data persistence.
• Operational Simplicity & Local Reliability for Standalone Kiosks: Unlike distributed cloud 
  applications, a self-service café kiosk functions as a dedicated on-premise hardware terminal. 
  Implementing a microservice architecture would introduce unjustifiable operational complexity, 
  inter-service networking latency, and orchestration failures on local terminal hardware. 
  Similarly, a pure remote client-server model introduces a fatal single point of failure during 
  café internet disruptions. Layered architecture enables self-contained, highly reliable local 
  execution where customer orders are processed seamlessly with guaranteed uptime.

3. Security Advantage (PCI-DSS & Credential Isolation):
The layered architecture enforces strict architectural boundaries that isolate sensitive credit 
card processing inside an encapsulated Payment Service Component. In accordance with PCI-DSS 
compliance standards, the touchscreen presentation layer never accesses raw credit card numbers, 
CVVs, or database internals. The UI merely delegates checkout requests to the Order Manager, which 
initiates an encrypted handshake via IPaymentService. The Payment Service interacts directly with 
the encrypted hardware card reader and external acquirer gateway, returning only an opaque 
authorization token. This prevents cardholder data tampering, interface sniffing, and malicious 
memory manipulation at the kiosk terminal.

4. Performance Benefit (Sub-Second Latency & In-Memory Caching):
Because all components reside within a unified, layered process runtime on the kiosk appliance, 
inter-component communication operates via instantaneous in-process function calls or lightweight 
IPC rather than high-overhead HTTP/REST network round-trips. Furthermore, since the café menu is 
compact and well-defined (3 coffee types: Espresso, Americano, Latte; 2 sizes: Small, Large), the 
Database Component and Order Manager Component can cache menu rules and pricing matrices directly 
in memory. This delivers sub-100ms touchscreen responsiveness and instant receipt dispatch, 
effectively eliminating order processing queues during peak morning café rush hours.
```

---

### Step 6: Git Submission Guide

To submit this lab through your GitHub repository as requested in the handout:

```bash
# Navigate to your repository root
cd e:\SE_LAB\lab03

# Check status of new lab deliverables
git status

# Add all lab 3 deliverables
git add Self_Service_Coffee_Kiosk_Component_Diagram.png
git add Self_Service_Coffee_Kiosk_Component_Diagram.pdf
git add Self_Service_Coffee_Kiosk_Component_Diagram.svg
git add Self_Service_Coffee_Kiosk_Component_Diagram.drawio
git add Lab3_Architectural_Justification.docx
git add Lab3_Architectural_Justification.pdf
git add Lab3_Complete_Report.pdf
git add README.md

# Commit the files
git commit -m "Complete SE Lab 3: Component Diagram and Architectural Justification"

# Push to your remote repository
git push origin main
```
