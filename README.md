E-commerce Order Management & Fulfillment Automation

An end-to-end e-commerce order management and fulfillment automation system built with n8n, designed to automate the order lifecycle, manage inventory, handle payment outcomes, detect payment timeouts, and prepare shipment notifications.

This project demonstrates how multiple automated workflows can work together to manage business operations while maintaining consistent order, payment, and inventory records.

Table of Contents

Project Overview

System Architecture

Workflow Details

Order Lifecycle

Database Design

Business Rules

Testing Scenarios

Technologies

Repository Structure

Scope and Limitations

Future Improvements

Project Overview

In an e-commerce business, order processing involves several interconnected operations, including customer validation, product availability checks, inventory reservation, payment tracking, timeout handling, and shipment preparation.

This project automates these operations through three interconnected n8n workflows.

The system uses structured data tables to store and manage:

Customer information

Product details and inventory

Orders and their statuses

Order items and quantities

Payment records and their statuses

The main goal is to demonstrate practical workflow automation, conditional logic, data manipulation, scheduled execution, and error-handling scenarios in an e-commerce environment.

System Architecture

The project consists of three independent but interconnected workflows:

Order Registration – Validates and registers customer orders.

Order Payment Timeout – Detects expired payment reservations and restores inventory.

Order Fulfillment – Processes paid orders and prepares shipment information.

Each workflow is exported as a separate JSON file and included in this repository.

Workflow Details

1. Order Registration

File: 01-order-registration.json

This workflow handles the initial order creation process.

Main operations:

Collects customer ID, product ID, quantity, and shipping address through an n8n form.

Validates whether the customer exists.

Checks whether the requested product exists and is active.

Verifies that sufficient stock is available.

Calculates the order total based on product price and requested quantity.

Creates an order with the initial status Pending Payment.

Creates the corresponding order item record.

Reserves inventory by decreasing the available stock.

Creates a payment record.

Evaluates a simulated payment result.

Successful payment:

Updates the order status to Paid.

Updates the payment status to Paid.

Failed payment:

Marks the payment as Failed.

Keeps the order in Pending Payment.

Restores the previously reserved product quantity.

2. Order Payment Timeout

File: 02-order-payment-timeout.json

This workflow automatically checks pending orders to identify payment reservations that have expired.

It runs on a scheduled trigger.

Main operations:

Retrieves orders with the status Pending Payment.

Compares the current time with the order's reservation expiration timestamp.

Identifies orders whose payment reservation has expired.

Updates the order status to Expired.

Retrieves the related order item.

Restores the reserved product quantity.

Updates the associated payment status to Expired.

This workflow prevents unpaid orders from keeping inventory reserved indefinitely.

3. Order Fulfillment

File: 03-order-fulfillment.json

This workflow handles the fulfillment stage after successful payment.

Main operations:

Retrieves orders with the status Paid.

Changes the order status to Processing.

Generates a unique-looking tracking code.

Saves the tracking code to the order record.

Updates the order status to Shipped.

Retrieves customer information.

Prepares a shipping confirmation email containing order and tracking information.

Updates the email preparation flag to prevent repeated preparation.

The workflow prepares the notification content but does not send an actual email.

Order Lifecycle

The normal order lifecycle is:

Order Registration → Pending Payment → Paid → Processing → Shipped

Alternative outcomes:

ScenarioOrder StatusPayment StatusInventorySuccessful paymentPaidPaidRemains reservedFailed paymentPending PaymentFailedRestoredPayment timeoutExpiredExpiredRestored 

Database Design

The project uses five n8n Data Tables.

TableResponsibilityCustomersStores customer informationProductsStores product details, prices, and stock quantitiesOrdersStores order information, shipping details, and lifecycle statusOrderItemsStores the product and quantity associated with each orderPaymentsStores payment identifiers, amounts, methods, and payment statuses 

Data Relationships

Each order references a customer through customerId.

Each order item references its order through orderid.

Each order item references a product through productid.

Each payment record references its order through orderid.

The orderid field connects order-related records across the system.

Business Rules

The automation follows these main business rules:

Orders can only be registered for existing customers.

Products must exist and be active.

Requested quantities cannot exceed available stock.

Inventory is reserved when an order is registered.

Failed payments trigger inventory restoration.

Unpaid orders are expired after their reservation deadline.

Expired orders trigger payment status updates and inventory restoration.

Only paid orders are eligible for fulfillment.

Shipment information is stored in the order record.

Shipping email content is prepared only once per order.

Testing Scenarios

The workflows were tested using different order and payment scenarios.

Test ScenarioExpected ResultValid customer and available productOrder registration succeedsInvalid customerOrder is rejectedInvalid or inactive productOrder is rejectedInsufficient inventoryOrder is rejectedSuccessful paymentOrder and payment become PaidFailed paymentPayment becomes Failed and stock is restoredExpired payment reservationOrder and payment become Expired and stock is restoredPaid order fulfillmentOrder becomes Shipped and tracking information is generated 

Screenshots of the workflows and selected data tables are available in the screenshots directory.

Technologies

n8n – Workflow automation and orchestration

n8n Data Tables – Structured data storage

JavaScript – Calculations and data transformations

Docker – Local environment deployment

GitHub – Version control and project documentation

Repository Structure

ecommerce-order-automation/ │ ├── README.md │ ├── workflows/ │ ├── 01-order-registration.json │ ├── 02-order-payment-timeout.json │ └── 03-order-fulfillment.json │ └── screenshots/ ├── workflow-01.png ├── workflow-02.png ├── workflow-03.png ├── orders-table.png └── payments-table.png 

Scope and Limitations

This project is a functional automation prototype. The following limitations apply to the current version:

Single Product per Order: Each order supports exactly one product. Multiple products within a single order are not supported.

Simulated Payment: Payment outcomes are simulated using Success and Failed values. No real payment gateway is connected.

Simulated Shipping: Tracking codes are generated automatically. No real courier or shipping API is integrated.

Email Preparation Only: Shipping confirmation email content is generated but not actually sent.

Inventory Concurrency: Advanced transaction handling and protection against simultaneous inventory updates are not implemented.

These limitations define the scope of the current implementation rather than features that are already available.

Future Improvements

Potential improvements for future versions include:

Integration with a real payment gateway.

Actual email delivery through an email service.

Integration with courier APIs.

Support for multiple products per order.

Improved inventory concurrency and transaction handling.

More advanced monitoring, reporting, and error handling.

Author

Developed as a practical portfolio project to demonstrate workflow automation and business process implementation using n8n.
