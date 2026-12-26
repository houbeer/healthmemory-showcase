# How HealthMemory works

```mermaid
flowchart LR
  subgraph Phone
    A[Flutter app]
    B[(Saved copies<br>and waiting scans)]
    C[Reminders]
  end
  subgraph Supabase
    D[Accounts]
    E[(PostgreSQL<br>row level security)]
    F[Server functions]
  end
  subgraph Cloudflare
    G[(Private files)]
    H[(Recovery copies)]
    I[Website and download]
  end
  A --> D
  A --> E
  A --> F
  A <--> B
  A --> C
  F --> E
  F --> G
  G --> H
  D --> J[Resend<br>account emails]
```

## Saving a document

```mermaid
sequenceDiagram
  participant P as Phone
  participant F as Server function
  participant S as Private storage
  participant D as Database
  P->>P: Remove the location from the photo and make it smaller
  P->>F: Upload, with the user's session
  F->>F: Check the owner, the size and the real file type
  F->>S: Store the file and a recovery copy
  F->>D: Note that this file was checked
  P->>D: Save the document
  D->>D: Refuse it if the file was not checked
```

## Opening a document

1. The app asks a server function for the file, with the user's session.
2. The function checks that the document belongs to that user and makes a link for one use, valid for one minute.
3. The link stops working after the first download.

## Principles

- **The server decides.** The app hides what a person may not do; the database refuses it.
- **Deleting means deleting.** Removing an account removes its files first, then its records and the sign-in. If a step fails, it can be repeated.
- **No health data in crash reports or logs.**
