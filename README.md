# ABC Data Support Assistant — Week 1

**Programme:** AnalystLab Africa — AI Engineering & Generative AI Internship
**Week 1:** AI Solution Design & Prompt Engineering Fundamentals
**Author:** Sheila Kimani

## Project Overview

This project designs an AI-powered customer support assistant for a fictional
mobile network client, ABC Communications Ltd. The assistant addresses a
common real-world problem: customers purchasing data bundles that turn out to
be slow, unresponsive, or unusable, and the lack of a fast, trustworthy way to
get an explanation or a refund.

## Deliverables

All documents are in [`/docs`](./docs):

| Document | Description |
|---|---|
| [Business Understanding Report](./docs/Business_Understanding_Report.docx) | The business problem, target users, and ethical risks, framed around the six business questions. |
| [AI Solution Design Document](./docs/AI_Solution_Design_Document.docx) | Scope, inputs/outputs, tone, and escalation logic for the assistant. |
| [Prompt Engineering Document](./docs/Prompt_Engineering_Document.docx) | 10 prompts covering the system role, common scenarios, edge cases, and an adversarial test. |
| [AI Response Evaluation Report](./docs/AI_Response_Evaluation_Report.docx) | Evaluation of 5 real AI responses against accuracy, honesty, tone, and safety. |
| [Responsible AI Reflection](./docs/Responsible_AI_Reflection.docx) | Reflection on ethical risks, centered on the risk of an assistant that quietly discourages legitimate refunds. |

## Key Design Principle

The central ethical concern shaping this design is that a support AI built
primarily to cut costs could end up making refunds harder to obtain while
still appearing helpful. Every part of this project — the solution scope, the
prompts, and the evaluation — was built to test and guard against that risk,
alongside honest handling of technical uncertainty (e.g. never guaranteeing a
network fix it cannot verify).

## Tools Used

Claude (Anthropic) was used for prompt testing and response evaluation.
