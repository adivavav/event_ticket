# Event Ticketing Platform

Event Ticketing Platform is a Laravel app for browsing events, booking tickets, and tracking payments through Midtrans.

## Key Features

Event management, ticket booking, checkout and transaction administration. CheckoutController and MidtransWebhookController identify the payment integration.

## Technology Stack

Laravel 12, PHP 8.2+, MySQL, Blade, Midtrans

## Data storage

Review the Laravel migrations. The repository also contains an SQL export requiring privacy review before reuse.

## Run locally

Use PHP 8.2 compatible with composer.json. Install dependencies with Composer, create a local environment file with a fresh MySQL database, generate the app key and migrate. Use sandbox credentials for any payment testing. Initialize the database through migrations. Keep the existing SQL export out of local setup until its user records are reviewed.

## Booking Flow

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TD
    A["Browse events"] --> B["Open event details"]
    B --> C["Choose a ticket and continue to checkout"]
    C --> D["Create transaction"]
    D --> E["Complete payment with Midtrans"]
    E --> F["Review transaction status"]
```

## Core Booking ERD

The event migration declares `category_id`. The transaction migration declares `event_id` and a unique `order_id`.

```mermaid
%%{init: {"theme": "neutral"}}%%
erDiagram
    CATEGORIES ||--o{ EVENTS : categorizes
    EVENTS ||--o{ TRANSACTIONS : receives
    EVENTS {
        int id PK
        int category_id FK
    }
    TRANSACTIONS {
        int id PK
        int event_id FK
        string order_id UK
    }
```
