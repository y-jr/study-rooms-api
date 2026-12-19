```mermaid
erDiagram
    Room {
        Id Id
        Name string
        Capacity int
        Location string
        OpensAt time
        ClosesAt time
        IsActive bool
    }

    Booking {
        Id Id
        RoomId Id
        UserId Id
        StartsAt datetime
        EndsAt datetime
        Status string
        CreatedAt datetime
    }

    User {
        Id Id
        Email string
        PasswordHash string
        Role string
        CreatedAt datetime
    }

    User ||--o{ Booking : "makes"
    Room ||--o{ Booking : "has"
```
