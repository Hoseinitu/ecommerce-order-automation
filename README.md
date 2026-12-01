E-commerce Order Management & Fulfillment Automation

An automated e-commerce order management system built with n8n. This project manages the order lifecycle, payment status, inventory updates, payment timeouts, and shipment preparation through three interconnected workflows.

Project Overview

The system automates key operations in an e-commerce business, from customer order registration to payment processing and shipment fulfillment.

It uses structured data tables to manage customers, products, orders, order items, and payments.

Workflows

1. Order Registration

01-order-registration.json

Collects customer order information through a form.

Validates customer and product information.

Checks product availability and stock quantity.

Calculates the order total.

Creates order and order-item records.

Updates product inventory.

Creates a payment record.

Handles successful and failed payment outcomes.

Restores inventory when payment fails.

2. Order Payment Timeout

02-order-payment-timeout.json

Runs automatically on a scheduled interval.

Checks orders with pending payments.

Compares the current time with the payment reservation expiration time.

Marks expired orders and payments.

Restores reserved product stock after payment expiration.

3. Order Fulfillment

03-order-fulfillment.json

Detects paid orders.

Updates order status to Processing and then Shipped.

Generates a tracking code.

Saves tracking information to the order record.

Retrieves customer information.

Prepares a shipping confirmation email.

Updates the email preparation flag to prevent repeated preparation.

Database Structure

The project uses five data tables:

TablePurposeCustomersCustomer informationProductsProduct details and inventoryOrdersOrder records and statusesOrderItemsProducts and quantities associated with ordersPaymentsPayment records and statuses 

Technologies

n8n

Docker

Data Tables

JavaScript

Workflow Automation

Order Lifecycle

Order Registration → Pending Payment → Paid → Processing → Shipped

Alternative outcomes include:

Failed payment: payment is marked as Failed and reserved stock is restored.

Payment timeout: order and payment are marked as Expired and reserved stock is restored.

Project Scope and Limitations

This version is a functional automation prototype with the following limitations:

Single Product per Order: Each order supports only one product. Multiple products within a single order are not supported in this version.

Simulated Payment: Payment results are simulated using Success and Failed outcomes. No real payment gateway is connected.

Simulated Shipping: Tracking codes are generated automatically; no real courier API is integrated.

Email Preparation Only: Shipping confirmation email content is prepared automatically but is not actually sent. Connecting an email service is a possible future enhancement.

Inventory Concurrency: Advanced handling of simultaneous stock updates is not implemented.

Repository Structure

ecommerce-order-automation/ │ ├── README.md ├── workflows/ │ ├── 01-order-registration.json │ ├── 02-order-payment-timeout.json │ └── 03-order-fulfillment.json │ ├── screenshots/ │ ├── workflow-01.png │ ├── workflow-02.png │ ├── workflow-03.png │ └── data-tables.png │ └── docs/ └── project-description.md 

Future Improvements

Integrate a real payment gateway.

Connect an email service for actual notifications.

Integrate a courier API for real shipment tracking.

Support multiple products per order.

Improve inventory concurrency and transaction handling.

Author

Developed as a practical n8n workflow automation project.
