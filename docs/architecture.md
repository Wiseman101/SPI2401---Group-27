
# KYUCampusGrade System Architecture

## Overview

KYUCampusGrade is a distributed grading system that allows lecturers to submit and publish student marks while students retrieve their results and receive notifications when results are published.

## System Architecture Diagram

```mermaid
flowchart TB
    L[Lecturer Client]
    S[Student Portal]
    N[Student Notification Client]

    NS[Pyro5 Name Server]
    GS[Grading Server]

    GR[Grading Service]
    SY[Concurrency Synchronization]
    SR[Subscription Registry]
    ND[Notification Dispatcher]
    NR[Notification Receiver]

    L --> NS
    S --> NS
    N --> NS

    NS -->|Service location| L
    NS -->|Service location| S
    NS -->|Service location| N

    L -->|Submit and publish marks| GR
    S -->|Retrieve marks| GR
    N -->|Subscribe| GR

    GS --> GR
    GR --> SY
    GR --> SR
    GR --> ND
    ND -->|Callback| NR
```

## Component Descriptions

- **Lecturer Client:** Allows lecturers to submit student marks and publish results.
- **Student Portal:** Allows students to retrieve published marks.
- **Student Notification Client:** Allows students to subscribe to result notifications.
- **Pyro5 Name Server:** Helps clients locate the grading service.
- **Grading Service:** Handles mark submission, validation, publication and retrieval.
- **Concurrency Synchronization:** Helps manage simultaneous requests.
- **Subscription Registry:** Stores student notification subscriptions.
- **Notification Dispatcher:** Delivers notifications asynchronously.
- **Notification Receiver:** Callback handler within the Student Notification Client that receives and displays notifications sent by the Notification Dispatcher.