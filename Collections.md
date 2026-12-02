# Event Registration Management System – Database Collections

## 1. Collections List

The database contains four collections:

- `users`
- `events`
- `registrations`
- `audit_logs`

## 2. Purpose of Collections

| Collection | Purpose |
|---|---|
| `users` | Stores account information for USER and ORGANIZER roles. |
| `events` | Stores event details, organizer information, and registration capacity. |
| `registrations` | Stores users' registrations for events and their registration status. |
| `audit_logs` | Records important actions performed by users and organizers. |

## 3. ER Diagram

The following diagram shows the collections, their fields, and their relationships.

```mermaid
erDiagram
    USERS {
        ObjectId _id
        string name
        string email
        string passwordHash
        string role
    }

    EVENTS {
        ObjectId _id
        string title
        string description
        datetime eventDate
        int capacity
        int registeredCount
        ObjectId organizerId
    }

    REGISTRATIONS {
        ObjectId _id
        ObjectId userId
        ObjectId eventId
        string status
        datetime registeredAt
    }

    AUDIT_LOGS {
        ObjectId _id
        ObjectId userId
        string action
        string entityType
        ObjectId entityId
        datetime timestamp
        object details
    }

    USERS ||--o{ EVENTS : organizes
    USERS ||--o{ REGISTRATIONS : makes
    EVENTS ||--o{ REGISTRATIONS : receives
    USERS ||--o{ AUDIT_LOGS : generates
```

## 4. Collection Relationships

| Relation | Type | Field |
|---|---|---|
| USERS → EVENTS | One-to-Many | `events.organizerId` references `users._id` |
| USERS → REGISTRATIONS | One-to-Many | `registrations.userId` references `users._id` |
| EVENTS → REGISTRATIONS | One-to-Many | `registrations.eventId` references `events._id` |
| USERS → AUDIT_LOGS | One-to-Many | `audit_logs.userId` references `users._id` |
| EVENTS / REGISTRATIONS → AUDIT_LOGS | Polymorphic Reference | `audit_logs.entityType` and `audit_logs.entityId` identify the affected entity |

## 5. Workflow

### USER
Register or log in → View available events → Register for an event → View registration status.

### ORGANIZER
Log in → Create and manage events → View event registrations.

### SYSTEM
Validate authentication and role permissions → Check event capacity → Save registration details → Update the event's registered count → Record relevant actions in audit logs.
