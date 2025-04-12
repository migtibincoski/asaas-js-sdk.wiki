# Welcome to the asaas-node-sdk Wiki!

The `asaas-node-sdk` is a modern and developer-friendly Node.js SDK designed to simplify integration with the [Asaas API](vscode-file://vscode-app/c:/Users/tibin/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html). This wiki will guide you through the setup, usage, and advanced features of the SDK.

> [!IMPORTANT]
> This package is still under development. Please be careful when using it! If you find a bug in it, feel free to create an issue [here](../issues) or suggest a pull request [here](../pulls).

## 📖 Table of Contents
- [Introduction](#introduction)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Core Features](#core-features)
- [Examples](#examples)
- [Error Handling](#error-handling)
- [Contributing](#contributing)

## Introduction
The asaas-node-sdk provides a clean and intuitive interface for interacting with the Asaas API. It supports operations like managing payments, subscriptions, and customers, while offering built-in TypeScript support for enhanced developer experience.

## Installation
~~To install the SDK, use either npm or yarn:~~
This package is not yet available for use.

## Getting Started
1. Import the SDK
```ts
import AsaasSdk from "asaas-node-sdk";
```
2. Initialize the SDK
```ts
const asaas = new AsaasSdk({
  apiKey: "your-asaas-api-key",
});
```
3. Create a Payment
```ts
const payment = await asaas.createNewPayment({
  customer: "customer-id",
  dueDate: "2023-12-31",
  value: 100.0,
  billingType: "BOLETO",
});
console.log(payment);
```

## Core Features
- ⚠️ Payment
  - ✅ Create new payment
  - ⚠️ List payments
  - ❌ Create new payment with credit card
  - ❌ Capture payment with Pre-Authorization
  - ❌ Pay a charge with a credit card
  - ❌ Retrieve payment billing information
  - ❌ Payment viewing information
  - ❌ Retrieve a single payment
  - ❌ Update existing payment
  - ❌ Delete payment
  - ❌ Restore removed payment
  - ❌ Retrieve status of a payment
  - ❌ Refund payment
  - ❌ Get digitable bill line
  - ❌ Get QR Code for Pix payments
  - ❌ Confirm cash receipt
  - ❌ Undo cash receipt confirmation
  - ❌ Sales simulator
  - ❌ Retrieve payment escrow in the Escrow Account
  - ❌ Recovering payment limits
- ❌ Sandbox Actions
- ❌ Payment with summary data
- ❌ Credit Card
- ❌ Payment Refund
- ❌ Payment Split
- ❌ Payment Document
- ❌ Customer
- ❌ Notification
- ❌ Installment
- ❌ Subscription
- ❌ Pix
- ❌ Pix Transaction
- ❌ Recurring Pix
- ❌ Payment Link
- ❌ Checkout
- ❌ Transfer
- ❌ Anticipation
- ❌ Payment Dunning
- ❌ Bill
- ❌ Mobile Phone Recharge
- ❌ Credit Bureau Report
- ❌ Financial Transaction
- ❌ Finance
- ❌ Account info
- ❌ Invoice
- ❌ Fiscal Info
- ❌ Webhook
- ❌ Subaccount
- ❌ Account Document
- ❌ Chargeback

## Examples
- Create a Customer
```ts
const customer = await asaas.createCustomer({
  name: "John Doe",
  email: "john.doe@example.com",
  cpfCnpj: "12345678900",
});
console.log(customer);
```
- List Payments
```ts
const payments = await asaas.listPayments();
console.log(payments);
```
- Handle Errors
```ts
try {
  const payment = await asaas.createNewPayment({
    customer: "invalid-customer-id",
    dueDate: "2023-12-31",
    value: 100.0,
    billingType: "BOLETO",
  });
} catch (error) {
  if (error instanceof AsaasSdkError) {
    console.error("Error:", error.message);
    console.error("Cause:", error.cause);
  }
}
```

## Error Handling
The SDK uses the AsaasSdkError class to provide detailed error messages. Errors include:

- **MISSING_PARAMETERS:** Required parameters are missing.
- **INVALID_PARAMETERS:** Parameters are invalid or incorrectly formatted.
- **REQUEST_FAILED:** The API request failed with an HTTP error.
- **NETWORK_ERROR:** A network issue occurred.
- **UNKNOWN_ERROR:** An unknown error occurred.

## Contributing
We welcome contributions! If you'd like to contribute:

- Fork the repository.
- Create a feature branch.
- Submit a pull request with your changes.
- For more details, see the [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) file.

## 📚 Documentation
For a full list of methods and features, visit the official Asaas API Reference or explore the SDK's source code.

Feel free to explore the other pages in this wiki for more detailed guides and advanced usage!