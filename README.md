# Real Estate Lead Management Automation

An AI-powered real estate lead management workflow built using **n8n**, **Google Gemini**, **Google Sheets**, **Gmail**, and **Slack**.

## Overview

This project automates the process of handling incoming real estate enquiries. It captures customer information, uses AI to analyse and classify leads, updates lead records, and notifies the relevant people through automated communication channels.

The goal is to reduce manual lead management, improve response efficiency, and help real estate teams prioritise potential customers.

## Key Features

- Automated capture of new real estate enquiries.
- AI-powered lead classification using Google Gemini.
- Lead categorisation into High-Value, Medium-Value, Low-Value, and Cold Leads.
- Automated customer email responses.
- Internal email notifications for the property team.
- Slack notifications for new enquiries.
- Google Sheets integration for lead tracking and updates.
- Lead ID generation and duplicate-processing prevention.

## Technologies Used

- n8n – Workflow automation
- Google Gemini – AI-powered lead analysis and classification
- Google Sheets – Lead data storage and management
- Gmail – Automated email communication
- Slack – Internal team notifications

## Workflow Overview

1. A customer submits a real estate enquiry through a form.
2. The workflow captures the submitted information.
3. Google Gemini analyses the enquiry and classifies the lead.
4. The workflow processes the classification and generates relevant responses.
5. Customer and internal email notifications are triggered.
6. Slack receives a notification about the new enquiry.
7. Google Sheets is updated with lead information and processing status.

## Repository Structure

- `workflow-v1.json` – Exported n8n workflow.
- `screenshots/` – Workflow and execution screenshots.
- `README.md` – Project documentation.

## Demo

Demo video and screenshots will be added soon.

## Project Status

**Version 1 – Completed**

Further improvements and advanced automation features may be introduced in future versions.

## Author

Developed as a practical AI automation project to explore workflow automation, AI-powered lead management, and business process optimisation.
