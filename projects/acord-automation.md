# ACORD document automation

**Context:** software engineering work at Banker Wealth & Insurance. This page describes the workflow at a high level; it does not distribute company implementation, prompts, forms, or customer information.

## Problem

From discussions about insurance workflows, I learned that finding information in documents and manually entering it into standardized ACORD forms can be time-consuming. The goal was to reduce repetitive entry while keeping users able to review the result.

## Workflow

```mermaid
flowchart LR
    USER[User uploads an insurance document] --> BACKEND[Backend]
    BACKEND --> CLAUDE[Claude API extracts relevant information]
    CLAUDE --> MAP[Map information to ACORD fields]
    MAP --> PDF[Populate PDF]
    PDF --> REVIEW[User reviews and corrects output]
```

The model call happens through the backend.

## My contribution

- Built the AI-assisted extraction and ACORD form-population workflow.
- Iterated on mapping using example insurance documents and correctly completed reference forms.
- Evaluated generated fields through automated comparisons and manual review, using errors to guide changes.
- Developed React/TypeScript features and worked directly with the founder to clarify requirements and refine workflows.

The broader existing application uses Angular/Ionic/TypeScript and Firebase; the web work uses React/TypeScript. I contributed to that application rather than building all of it.

## The difficult part

An output can look complete while information is assigned to the wrong field. I compared generated forms with reference forms to find those errors. Manual review complemented automated checks, and users could review and correct generated output.

## What I learned

- Extracting a value and assigning it to the correct destination are separate problems.
- Reference examples make mapping failures easier to diagnose.
- A completed PDF is not proof that its information is correct.
- Human review has to be part of the workflow.

## Scope

I haven't published accuracy, time-saving or adoption figures. Company code, prompts, forms and customer data stay private.
