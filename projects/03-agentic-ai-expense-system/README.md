# Project 03 · Agentic AI Expense Reporting System

## Executive premise

A legacy industrial manufacturer wants to reduce the burden of expense reporting through a multi-agent workflow. The system must extract receipt data, apply policy, recommend a decision, and reimburse employees without turning ambiguous model output into financial fact.

![First page of the branded agentic expense-reporting project brief](preview.png)

## System intervention

The project traces the original workflow and addresses five product-leadership challenges:

- **Bug repair:** Agent 1 can guess ambiguous receipt fields and save them directly. The fix adds typed fields, source evidence, confidence thresholds, arithmetic and duplicate checks, and a `Needs Correction` state instead of allowing invented values to persist.
- **Human review:** Reports above $500, policy exceptions, duplicates, and low-confidence extractions are blocked before payment and routed to an accountable reviewer.
- **Privacy:** The analysis identifies seven exposure points, including the database as a distinct risk. Agents 1–3 and the database operate inside private subnets in a private VPC or equivalent on-premises environment with no public endpoints.
- **Workflow extension:** Group-outing itemization allows one receipt to be divided across attendees, business and personal portions, departments, and cost centers while preserving reconciliation.
- **Operational cost:** The brief distinguishes flat-low, flat-high, and volume-variable cost drivers so leaders can plan controls before usage scales.

## Responsible implementation

The proposed workflow minimizes data collection, separates evidence from decision data, encrypts information in transit and at rest, restricts service accounts, supports EU-region processing, and preserves an auditable route for employees to correct or challenge decisions. The mobile UI remains outside the private boundary by design and communicates only through a controlled encrypted gateway.

## Files

- [Read the PDF](Jamaal_Davis_Agentic_Expense_Reporting_System.pdf)
- [Download the editable Word document](Jamaal_Davis_Agentic_Expense_Reporting_System.docx)

This version includes the reviewer-requested database vulnerability and explicit private-infrastructure boundary.
