# Modelo de domínio

```mermaid
erDiagram
    Room {
        uuid Id PK
        string Name
        int Capacity
        string Location
        time OpensAt
        time ClosesAt
        bool IsActive
    }

    Booking {
        uuid Id PK
        uuid RoomId FK
        uuid UserId FK
        timestamptz StartsAt
        timestamptz EndsAt
        string Status "Confirmed or Cancelled"
        timestamptz CreatedAt
    }

    User {
        uuid Id PK
        string Email UK
        string PasswordHash
        string Role "Student or Admin"
        timestamptz CreatedAt
    }

    User ||--o{ Booking : makes
    Room ||--o{ Booking : has
```

- Um utilizador faz zero ou mais reservas.
- Uma sala pode ter zero ou mais reservas.
