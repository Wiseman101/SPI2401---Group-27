
# KYUCampusGrade System Diagrams

## 1. Sequence Diagram

This diagram illustrates how a student subscribes to notifications, how a lecturer publishes results, and how the student retrieves their mark.

```mermaid
sequenceDiagram
    actor Student
    participant NC as Notification Client
    participant GS as Grading Service
    participant SR as Subscription Registry
    actor Lecturer
    participant LC as Lecturer Client
    participant ND as Notification Dispatcher
    participant NR as Notification Receiver
    participant SP as Student Portal

    Student->>NC: Enter student ID and unit code
    NC->>GS: Subscribe
    GS->>SR: Register subscription
    GS-->>NC: Confirm subscription

    Lecturer->>LC: Enter student mark
    LC->>GS: Submit mark
    GS-->>LC: Confirm submission

    Lecturer->>LC: Publish results
    LC->>GS: Publish marks
    GS->>SR: Retrieve subscribers
    SR-->>GS: Return subscribers
    GS->>ND: Dispatch notifications
    ND->>NR: Send notification
    NR-->>Student: Display notification

    Student->>SP: Request mark
    SP->>GS: Get published mark
    GS-->>SP: Return mark
    SP-->>Student: Display mark
```

## 2. Activity Diagram

This diagram illustrates the workflow followed when lecturers submit and publish marks and students retrieve results.

```mermaid
flowchart TD
    A([Start])
    B[Lecturer opens portal]
    C[Enter student ID, unit code and mark]
    D{Is the mark valid?}
    E[Display validation error]
    F[Submit mark]
    G{Submission successful?}
    H[Display submission error]
    I{Publish results?}
    J[Keep results unpublished]
    K[Publish unit results]
    L[Retrieve student subscriptions]
    M[Dispatch notifications]
    N[Student receives notification]
    O[Student opens portal]
    P[Enter student ID and unit code]
    Q[Request published mark]
    R{Are results published?}
    S[Display mark]
    T[Display results unavailable]
    U([End])

    A --> B --> C --> D
    D -- No --> E --> C
    D -- Yes --> F --> G
    G -- No --> H --> U
    G -- Yes --> I
    I -- No --> J --> U
    I -- Yes --> K --> L --> M --> N
    N --> O --> P --> Q --> R
    R -- Yes --> S --> U
    R -- No --> T --> U
```
