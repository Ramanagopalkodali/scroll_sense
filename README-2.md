# ScrollSense

**Relational Database Design and Implementation**  
Course project for **DA3406: Data Management, IIT Madras**  
Author: **Ramana Gopal Kodali**

## Overview

ScrollSense is a database design project for a short-video platform with AI-assisted recommendations and conversational search. It models how user accounts, content, engagement events, and AI-agent interactions connect within a relational database.

The project translates application requirements into an ER model and a SQLite implementation, with an emphasis on data integrity, historical traceability, and clear design decisions.

## What the Database Models

- **Users and accounts:** authentication identities, handle histories, account states, and user interests.
- **Content and social interactions:** videos, audio tracks, moderation decisions, follows, blocks, and mutes.
- **Engagement telemetry:** impressions, viewing segments, likes, retractions, saves, shares, comments, and reports.
- **AI-agent records:** sessions, conversation turns, nested tool calls, recommendations, and evaluation feedback.
- **Versioned information:** prompt templates, model pricing, and creator monetisation tiers.

## Core Concepts and Techniques

- **ER modelling and relational design** to define entities, relationships, keys, and the meaning of each record.
- **Referential integrity and SQL constraints** to maintain valid relationships and enforce business rules.
- **Triggers** to enforce rules involving viewing segments, account recovery periods, handle changes, and like retractions.
- **Temporal data modelling** to preserve changes over time through validity intervals and historical records.
- **Indexes** to support relationship and time-based lookups.
- **Design documentation** to explain assumptions, modelling choices, and engineering trade-offs.

## Technology

**SQLite and SQL**, with foreign keys, CHECK constraints, triggers, indexes, and JSON validation for tool-call arguments.

The project focuses on the database foundation that supports the platform's application and analytical workflows.
