# HelpDeskTicketSystem — Domain Class Diagram (UML)

Poniżej znajduje się docelowy, **domenowy** diagram klas dla systemu HDTS.
Diagram celowo pomija klasy implementacyjne i koncentruje się na modelu biznesowym.

## Założenia modelu domenowego

- Aktorzy domenowi: `User`, `Support Agent`, `Administrator` (role realizowane przez RBAC).
- Diagram przedstawia encje domenowe i ich relacje, bez wzorców implementacyjnych.
- Trwałość danych: relacyjna baza PostgreSQL.

## Klasy domenowe

### `User`
Atrybuty:
- `id : int`
- `username : string`
- `email : string`
- `first_name : string`
- `last_name : string`
- `is_staff : bool`
- `is_superuser : bool`

### `Ticket`
Atrybuty:
- `id : int`
- `title : string`
- `description : text`
- `status : TicketStatus`
- `priority : TicketPriority`
- `created_at : datetime`
- `updated_at : datetime`
- `due_date : date`

### `Category`
Atrybuty:
- `id : int`
- `name : string`
- `description : text`
- `created_at : datetime`

### `Comment`
Atrybuty:
- `id : int`
- `message : text`
- `visibility : CommentVisibility`
- `created_at : datetime`

### `Attachment`
Atrybuty:
- `id : int`
- `file_name : string`
- `file_path : string`
- `uploaded_at : datetime`

### `Notification`
Atrybuty:
- `id : int`
- `type : string`
- `message : string`
- `is_read : bool`
- `created_at : datetime`

### `TicketStatusHistory`
Atrybuty:
- `id : int`
- `old_status : TicketStatus`
- `new_status : TicketStatus`
- `changed_at : datetime`

## Enumeracje

### `TicketStatus`
- `OPEN`
- `IN_PROGRESS`
- `RESOLVED`
- `CLOSED`

### `TicketPriority`
- `LOW`
- `MEDIUM`
- `HIGH`
- `CRITICAL`

### `CommentVisibility`
- `PUBLIC`
- `INTERNAL`

## Diagram klas (Mermaid UML)

```mermaid
classDiagram

class User {
  +id: int
  +username: string
  +email: string
  +first_name: string
  +last_name: string
  +is_staff: bool
  +is_superuser: bool
}

class Ticket {
  +id: int
  +title: string
  +description: text
  +status: TicketStatus
  +priority: TicketPriority
  +created_at: datetime
  +updated_at: datetime
  +due_date: date
}

class Category {
  +id: int
  +name: string
  +description: text
  +created_at: datetime
}

class Comment {
  +id: int
  +message: text
  +visibility: CommentVisibility
  +created_at: datetime
}

class Attachment {
  +id: int
  +file_name: string
  +file_path: string
  +uploaded_at: datetime
}

class Notification {
  +id: int
  +type: string
  +message: string
  +is_read: bool
  +created_at: datetime
}

class TicketStatusHistory {
  +id: int
  +old_status: TicketStatus
  +new_status: TicketStatus
  +changed_at: datetime
}

class TicketStatus {
  <<enumeration>>
  OPEN
  IN_PROGRESS
  RESOLVED
  CLOSED
}

class TicketPriority {
  <<enumeration>>
  LOW
  MEDIUM
  HIGH
  CRITICAL
}

class CommentVisibility {
  <<enumeration>>
  PUBLIC
  INTERNAL
}

User "1" --> "0..*" Ticket : created_by
User "1" --> "0..*" Ticket : assigned_to
User "1" --> "0..*" Notification : recipient

Ticket "1" --> "1" Category : category
Category "1" --> "0..*" Ticket : tickets

Ticket "1" --> "0..*" Comment : comments
Comment --> Ticket
Comment --> User : author

Ticket "1" --> "0..*" Attachment : attachments
Attachment --> Ticket

Ticket "1" --> "0..*" TicketStatusHistory : status_history
TicketStatusHistory --> Ticket
TicketStatusHistory --> User : changed_by

Notification --> User

Ticket --> TicketStatus
Ticket --> TicketPriority
Comment --> CommentVisibility


flowchart TD
    A[User logs in] --> B{Is user logged in?}
    B -- No --> A
    B -- Yes --> C[User creates ticket: title, description, category, priority]
    C --> D[Initial status is OPEN]
    D --> E[Ticket is added to global queue]
    E --> F[Support Agent or Admin reviews queue]
    F --> G[Ticket is assigned to support agent]
    G --> H[Support agent analyzes ticket]
    H --> I{Are additional details required?}
    I -- Yes --> J[Add public comment and request more information]
    J --> H
    I -- No --> K[Support agent updates ticket status]
    K --> L[System saves ticket status history]
    L --> M[System sends email notification]
    M --> N{Is status RESOLVED or CLOSED?}
    N -- No --> H
    N -- Yes --> O[User tracks status on dashboard]
    O --> P[End process]
