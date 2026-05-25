# n8n API Integration & Monitoring Workflows

## Overview
This project contains n8n workflows created for the automation assessment. The workflows demonstrate API integration, data transformation, conditional routing, notification handling, error monitoring, and uptime monitoring.

---

# Task 2  Crypto Digest Workflow

## APIs Used
- CoinGecko API
- Telegram Bot API

## Workflow Logic
The workflow runs on a scheduled interval and fetches cryptocurrency market data from CoinGecko. The data is filtered to keep only the top 5 cryptocurrencies by market capitalization.

An IF node checks whether the 24-hour price change exceeds a configured threshold. Coins matching the condition are enriched using a second CoinGecko API endpoint to fetch additional details such as market rank and homepage links.

The final enriched digest is sent to Telegram using a bot credential stored securely inside n8n.

---

# Error Handling Workflow

A separate Error Trigger workflow was implemented to prevent silent failures. If any workflow execution fails, an automatic Telegram alert is sent with workflow and error details.

This improves operational visibility and debugging.

---

# Bonus Task Uptime Monitor

The uptime monitoring workflow checks the availability of the tested web application every 5 minutes.

The workflow:
- sends an HTTP request to the target application
- validates the HTTP status code
- sends Telegram alerts for non-200 responses

The monitoring workflow uses the same Telegram notification channel as Task 2.

---

# Files Included

- Task2_Workflow_Jatin.json
- Task2_ErrorHandler_Jatin.json
- Bonus_UptimeMonitor_Jatin.json
- Workflow screenshots
- Telegram output screenshots