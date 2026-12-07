# CDO Platform AI Assistant — Chatbot Architecture

# Overview

This document explains how the CDO Platform AI Assistant itself is built — the
chat application users talk to. It is separate from n8n's own architecture:
this document covers the assistant that answers questions about n8n, Fabric,
GitHub, and Power BI, not the automation platforms it answers questions about.

# High-Level Architecture

The assistant is made up of a chat interface, a backend that manages
conversations, an intelligent router that figures out what a question is
about, a set of specialist assistants (one per domain), a shared AI engine,
and a monitoring layer that watches everything.

![Chatbot Architecture](https://cdostorageacct.blob.core.windows.net/n8n-chatbot/n8n_images/CdoPlatformChatbotArchitecture.png)

## Chat Interface

This is the web page users type into. It shows the conversation, streams the
assistant's answer in as it's generated (rather than waiting for the whole
response), and shows a live "thinking" trace so users can see what the
assistant is doing behind the scenes. Users sign in with their normal
DigitalRealty (Microsoft Entra ID) account — no separate login required.

## Backend / Conversation Manager

Every message a user sends passes through a backend service that keeps the
conversation connected in real time, so answers can stream back word-by-word
instead of appearing all at once.

## Intelligent Router

Before answering, the assistant first figures out **what the question is
about** — n8n, Microsoft Fabric, GitHub, Power BI, or something else — using
an AI model dedicated to classification. This is what lets one assistant
correctly handle very different kinds of questions without users needing to
pick a topic themselves.

**Why a router instead of one single assistant?** Each domain (n8n, Fabric,
GitHub, Power BI) has very different documentation, terminology, and rules.
Routing first means each question reaches the assistant best equipped to
answer it accurately, instead of one generic assistant guessing across all
domains at once.

## Specialist Assistants

Once the router decides the topic, the question is handed to the specialist
for that domain:

- **n8n Assistant** — answers questions about n8n workflows, credentials,
  access requests, and n8n's own architecture, using DigitalRealty's internal
  n8n documentation as well as n8n's official public documentation.
- **Fabric Assistant** — answers questions about Microsoft Fabric (Lakehouse,
  Warehouse, pipelines, naming standards, governance) using a curated set of
  internal Fabric documentation, falling back to Microsoft's own
  documentation when needed.
- **GitHub Assistant** — answers questions about repositories, pull requests,
  and code changes.
- **Power BI Assistant** — answers questions about reports, datasets, and
  refresh schedules.
- **Project Update Assistant** — handles project status updates for a
  limited rollout group.
- **External Connector Assistant** — answers questions using any external
  systems a user has connected (via MCP), when a question falls outside the
  domains above.

## Shared AI Engine

All specialist assistants share the same underlying AI service (Azure
OpenAI) to generate their answers. Sharing one service keeps behavior
consistent and access centrally managed, rather than each assistant relying
on a separate AI setup.

## Conversation Logging

Every question and answer is logged so that issues can be investigated and
usage can be reviewed later, in the same way a support ticketing system
keeps a record of past conversations.

## Observability & Monitoring

Behind the scenes, the assistant tracks how long each step takes, how much
AI usage each answer consumes, and what each specialist assistant is doing in
real time. This is surfaced back to an internal dashboard so the team can
spot slow responses or errors quickly, similar to how Azure Monitor watches
the n8n infrastructure itself.

## Request Flow

User asks a question in the chat interface → question reaches the backend →
the Intelligent Router decides which specialist assistant should answer →
that assistant researches the answer (using its own documentation and the
shared AI engine) → the answer streams back to the user in real time, while
usage and performance data flow into the observability dashboard.
