# Tables

## Description
Tables represent the **physical tables inside the bar**.  
Each table has a **unique number** and can be associated with a **QR code** that allows customers to order directly from that table.

---

# User Stories

## Admin

As an admin I want to **see all existing tables**.

As an admin I want to **remove tables that don't exist anymore** so that people can't order on a table that doesn't exist.

As an admin I want to **select a table and create an ordering QR code for it** so that I can place that on that table.

As an admin I want to **add new tables** so that I can make a QR code for the new table.

As an admin I want to **create a QR code and receive a PNG with the QR code and the table number** so that I can quickly see for which table a QR code is.

# User
As a user I want to scan the qr code on a table and get to the menu.

As a user I want to know that I cannot scan a random code on a table.

---

# API

The API for managing tables will allow administrators to manage tables and generate QR codes.

Planned endpoints:

| Method | Endpoint | Description |
|------|------|------|
| GET | `/api/tables` | Get all tables |
| GET | `/api/tables/{id}` | Get a specific table |
| POST | `/api/tables` | Create a new table |
| DELETE | `/api/tables/{id}` | Delete a table |
| GET | `/api/tables/{id}/qrcode` | Generate QR code for table |

---
# POST `/api/tables`
## Request
```json
{
  "tableNumber": 5
}
```

You do NOT send `id` — the database generates it automatically.

## Response
```json
{
  "id": 1,
  "tableNumber": 5
}
```

---
# Table Model

The `Table` model represents a physical table in the bar.

```csharp
public class Table
{
    [Key]
    public int Id { get; set; }

    public int TableNumber { get; set; }
}
```

---

# Table Object Example

Example JSON representation of a table:

```json
{
  "id": 1,
  "tableNumber": 5
}
```

| Field | Type | Description |
|------|------|-------------|
| Id | int | Unique identifier for the table |
| TableNumber | int | The visible table number in the bar |

---

# QR Code Concept

Each table will have a **QR code** that links to the ordering system.

Example URL encoded in the QR code:

```
https://rij62.be/order?table=5
```

When scanned, the system will automatically know **which table the order belongs to**.

The generated QR code image should contain:
- The **QR code**
- The **table number displayed visually**
- A **PNG format** for easy printing.