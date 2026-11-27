# EvenQ API

> REST backend of **EvenQ**, an event-ticketing and membership platform. Built with **ASP.NET Core 3.1**, **Entity Framework Core 5** and **SQL Server**.

![.NET Core](https://img.shields.io/badge/.NET%20Core-3.1-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120)
![EF Core](https://img.shields.io/badge/EF%20Core-5.0-6DB33F)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927)
![REST API](https://img.shields.io/badge/REST-JSON-0A7EA4)

## Table of contents

- [About EvenQ](#about-evenq)
- [Features](#features)
- [Architecture](#architecture)
- [Data model](#data-model)
- [API reference](#api-reference)
- [Getting started](#getting-started)
- [Project status and limitations](#project-status-and-limitations)

## About EvenQ

EvenQ is a platform for organising events and selling tickets to a community of members. Members join by invitation (referral code), browse upcoming events, buy tickets and memberships, and show a QR-code ticket at the entrance, where staff scan it with the mobile app.

The system consists of three applications:

| Repository | Role | Stack |
|---|---|---|
| **EvenQ_API** (this repository) | REST API and database | ASP.NET Core 3.1, EF Core 5, SQL Server |
| [EvenQ_WepApp](https://github.com/MatejKatic/EvenQ_WepApp) | Web application for members and administrators | ASP.NET Core MVC (.NET 5) |
| [EvenQ_AndroidApp](https://github.com/MatejKatic/EvenQ_AndroidApp) | Android app: events, tickets, chat, ticket scanning | Kotlin |

```mermaid
flowchart LR
    MOB["Android app<br/>Kotlin"]
    WEB["Web app<br/>ASP.NET Core MVC"]
    API["EvenQ REST API<br/>ASP.NET Core 3.1"]
    DB[("SQL Server")]
    AUTH["Firebase Authentication"]
    CHAT["Firebase Realtime Database<br/>event chat"]
    PAY["PayPal checkout"]

    MOB -->|"REST / JSON"| API
    WEB -->|"REST / JSON"| API
    API -->|"EF Core"| DB
    MOB --> AUTH
    WEB --> AUTH
    MOB --> CHAT
    WEB --> PAY
```

Users sign in with Firebase Authentication inside the client applications. The API stores each member's profile under the Firebase user ID, together with events, venues, tickets, payment records and referrals.

## Features

- **Events** — create, update, delete and list events with title, description, date, ticket price, poster image and venue; a dedicated endpoint returns upcoming events only, and events can be searched by title.
- **Locations** — venues with city, street and map coordinates.
- **Members** — profiles keyed by Firebase UID with an administrator flag, membership status, a personal referral code and the number of invitations left.
- **Tickets** — link a member to an event and carry the QR-code payload plus a validity flag, which is cleared when the ticket is scanned at the entrance.
- **Payments** — records of ticket and membership purchases (purchase date, valid-until date, membership flag).
- **Referrals** — validation of referral codes during registration (each successful check consumes one invitation of the code's owner) and inviter / invitee records.

## Architecture

The project follows a classic layered structure with the repository pattern and dependency injection:

```text
HTTP request ──► Controller ──► repository interface ──► repository ──► AppDbContext (EF Core) ──► SQL Server
```

Each entity has its own controller, interface and repository; the repositories are registered as scoped services in `Startup.cs`. The database schema is managed with EF Core code-first migrations.

```text
EvenQ_API.sln
EvenQ_API/
├── Program.cs                 # host bootstrap
├── Startup.cs                 # DbContext, repository registration, request pipeline
├── Controllers/               # Event, Location, Member, Payment, Refferals, Ticket
├── Repo/                      # I*-interfaces and their EF Core implementations
├── Model/                     # AppDbContext and the six entities
├── Migrations/                # EF Core migrations and model snapshot
├── Attributes/
│   └── ApiKeyAttribute.cs     # header-based API-key filter (not applied to the controllers)
├── Properties/launchSettings.json
└── appsettings.json           # connection string and settings
```

## Data model

| Entity | Fields | Relationships |
|---|---|---|
| **Member** | `UID` (primary key, Firebase user ID), `FirstName`, `LastName`, `RefferalCode`, `IsAdmin`, `NumberOfRefferals`, `MembershipValid` | owns tickets; appears as inviter / invitee in referrals |
| **Location** | `IDLocation`, `City`, `Street`, `Coordinates` | has many events |
| **Event** | `IDEvent`, `Title`, `Description`, `PosterImage` (binary), `Date`, `TicketPrice`, `LocationId` | belongs to one location; has many tickets |
| **Ticket** | `IDTicket`, `TicketQR`, `IsValid`, `MemberId`, `EventId` | belongs to one member and one event |
| **Payment** | `IDPayment`, `DateBought`, `DateValid`, `IsMembership`, `UID` | refers to a member by UID |
| **Refferal** | `IDRefferal`, `InviterId`, `InviteeId`, `Date` | two references to members |

Deleting a location cascades to its events, and deleting an event cascades to its tickets.

## API reference

All endpoints live under `/api`, accept and return JSON, and use the entity classes directly as request and response bodies. Missing records produce `404`, ID mismatches on updates produce `400`, and created records return `201`.

### Events — `/api/Event`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/Event` | All events, including their location |
| `GET` | `/api/Event/UpcomingEvents` | Events dated after the current UTC time |
| `GET` | `/api/Event/{id}` | One event by numeric ID |
| `GET` | `/api/Event/{name}` | Events whose title contains the given text |
| `POST` | `/api/Event` | Create an event (the referenced location must already exist) |
| `PUT` | `/api/Event/{id}` | Update an event |
| `DELETE` | `/api/Event/{id}` | Delete an event |

### Locations — `/api/Location`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/Location` | All locations |
| `GET` | `/api/Location/{id}` | One location by numeric ID |
| `GET` | `/api/Location/{searchLocation}` | Search by city or street |
| `POST` | `/api/Location` | Create a location |
| `PUT` | `/api/Location/{id}` | Update a location |
| `DELETE` | `/api/Location/{id}` | Delete a location and its events |

### Members — `/api/Member`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/Member` | All members |
| `GET` | `/api/Member/{uid}` | One member by Firebase UID |
| `GET` | `/api/Member/MemberName/{name}` | Search by first or last name |
| `GET` | `/api/Member/Admin/{uid}` | Returns the member only if they are an administrator, otherwise `404` — used by the clients as an admin check |
| `GET` | `/api/Member/Check/{referralCode}` | Returns `true` if the referral code is valid and its owner has invitations left; consumes one invitation |
| `POST` | `/api/Member` | Create a member profile |
| `PUT` | `/api/Member/{uid}` | Update a member, including administrator flag and membership status |
| `PUT` | `/api/Member/Admin/{uid}` | Update first and last name only |
| `DELETE` | `/api/Member/{uid}` | Anonymise a member and remove the Firebase account (the Firebase part is not finished, see limitations) |

### Tickets — `/api/Ticket`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/Ticket` | All tickets with member and event |
| `GET` | `/api/Ticket/{uid}` | All tickets of one member |
| `POST` | `/api/Ticket` | Create a ticket |
| `PUT` | `/api/Ticket/{id}` | Update a ticket — used by the Android scanner to mark a ticket as used |
| `DELETE` | `/api/Ticket/{id}` | Delete a ticket |

### Payments — `/api/Payment`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/Payment` | All payment records |
| `GET` | `/api/Payment/{id}` | One payment record by numeric ID |
| `GET` | `/api/Payment/{UID}` | Payment records of one member |
| `POST` | `/api/Payment` | Store a payment record |
| `PUT` | `/api/Payment/{id}` | Update a payment record |
| `DELETE` | `/api/Payment/{id}` | Delete a payment record |

### Referrals — `/api/Refferals`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/Refferals/{id}` | One referral with inviter and invitee |
| `POST` | `/api/Refferals` | Create a referral |
| `PUT` | `/api/Refferals/{id}` | Update a referral |

> The spelling `Refferal` is used consistently in the code and therefore in routes and JSON property names.

## Getting started

### Prerequisites

- [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet/3.1)
- A SQL Server instance (LocalDB, SQL Server Express or Azure SQL)
- The EF Core command-line tool in a 5.x version, matching the project's EF Core packages: `dotnet tool install --global dotnet-ef --version 5.0.10`

### Run locally

```bash
git clone https://github.com/MatejKatic/EvenQ_API.git
cd EvenQ_API/EvenQ_API
```

1. **Configure the database.** Set `ConnectionStrings:DBConnection` to your own SQL Server database. Prefer an environment variable over editing `appsettings.json`, so that credentials stay out of source control:

   ```bash
   # PowerShell: $env:ConnectionStrings__DBConnection = "Server=...;Database=Evenq;..."
   export ConnectionStrings__DBConnection="Server=...;Database=Evenq;..."
   ```

2. **Create the schema** from the migrations:

   ```bash
   dotnet ef database update
   ```

3. **Start the API:**

   ```bash
   dotnet run
   ```

The API listens on `https://localhost:5001` and `http://localhost:5000` (IIS Express profile: `http://localhost:4370`). Try `GET https://localhost:5001/api/Event` in a browser or an HTTP client such as Postman. To use this instance from the web or Android client, change the base URL configured in those projects.

## Project status and limitations

EvenQ was built as a software project in 2022 and is kept here as a portfolio piece. It is a functional prototype, not a production-ready service:

- The hosted instance that the client applications point to is no longer online, so the system has to be self-hosted to be tried out.
- The API does not authenticate or authorise callers. A header-based API-key filter exists (`Attributes/ApiKeyAttribute.cs`) but is not applied to the controllers; user identity is handled by Firebase in the clients.
- The payment endpoints only store records. The payment itself is handled in the web client.
- Member deletion is incomplete: the call that should remove the Firebase account is not wired up.
- A few routes read their argument from the query string instead of the path, because the parameter name differs from the route template (location search, payment search, payment delete).
- There is no OpenAPI / Swagger description and no automated test suite.
- .NET Core 3.1 has reached end of support; a current deployment should be migrated to a supported .NET version.

---

Maintained by [MatejKatic](https://github.com/MatejKatic)
