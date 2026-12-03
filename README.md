# Shopify Inventory Alert Automation

An n8n workflow that checks product inventory levels and sends a Gmail
notification when stock falls below a defined reorder level.

> **Project status:** Demo / prototype using mock inventory data. This
> version is not connected to a live Shopify store or Shopify Admin API.

## Overview

The workflow is designed to run on a schedule, prepare inventory data,
compare the current stock quantity with the reorder level, and send an
email alert when stock is low.

![Workflow overview](assets/workflow-overview.png)

## How It Works

1.  **Schedule Trigger** --- configured to run daily at 9:00.
2.  **Edit Fields** --- provides mock product inventory data.
3.  **IF** --- checks whether `stock_quantity` is less than
    `reorder_level`.
4.  **Gmail** --- sends a low-stock email when the condition is true.
5.  **False branch** --- ends without sending a low-stock email when
    inventory is at or above the reorder level.

## Example Test Data

  Field             Example value
  --------------- ---------------
  Product name            T-shirt
  Current stock                 3
  Reorder level                 5

Because `3 < 5`, the workflow follows the **true** branch and sends an
email.

## Email Alert Example

The notification includes the product name, current stock quantity,
reorder level, and a restocking reminder.

![Low stock alert email](assets/low-stock-alert-email.png)

## Workflow Test Screenshot

![Workflow execution screenshot](assets/inventory-workflow-test.png)

The screenshot currently shows the workflow canvas. Add a separate
execution screenshot of the **false** branch to demonstrate the in-stock
test (for example, current stock `10` and reorder level `5`) with the
Gmail node not executed.

## Repository Structure

``` text
shopify-inventory-alert-automation/
├── README.md
├── workflow.json
└── assets/
    ├── workflow-overview.png
    ├── low-stock-alert-email.png
    └── inventory-workflow-test.png
```

## Requirements

-   An n8n instance
-   A Gmail account connected through n8n credentials

## Setup

1.  Open your n8n instance.
2.  Import `workflow.json`.
3.  Open the Gmail node and select your own Gmail OAuth2 credential.
4.  Set the recipient email address to your intended test inbox.
5.  Review the mock inventory values in the **Edit Fields** node.
6.  Run the workflow manually to test both branches.

## Important Notes

-   This repository contains a demonstration workflow with **mock
    inventory data**.
-   It does **not** currently retrieve live product inventory from
    Shopify.
-   The schedule is configured for 9:00, but the exported workflow is
    currently inactive. Activate or publish it in n8n only after testing
    and confirming the schedule and timezone.
-   Before sharing the exported workflow publicly, review it and remove
    personal email addresses, instance-specific identifiers, and any
    sensitive configuration. Never publish OAuth client secrets, access
    tokens, passwords, or credential data.
-   The Gmail credential itself must be configured separately in the
    importing n8n instance.

## Future Improvements

-   Connect to Shopify using a supported Shopify trigger, webhook, or
    API integration.
-   Monitor multiple products.
-   Add a separate in-stock / recovery notification if needed.
-   Improve error handling and execution monitoring.
