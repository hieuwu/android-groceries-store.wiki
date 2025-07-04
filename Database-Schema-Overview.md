# Database Schema Overview

Below is text-based database schema for easier set up.

## Categories
- Fields:
  - `id`: UUID (Primary Key, auto-generated)
  - `name`: Text (Required)
  - `image`: Text
- Constraints:
  - Primary Key: `id`

## Line Items
- Fields:
  - `id`: Bigint (Primary Key, auto-generated)
  - `lineitemid`: Bigint (Unique)
  - `productid`: Text (Required)
  - `orderid`: UUID (Required)
  - `quantity`: Bigint (Required)
  - `subtotal`: Double Precision (Required)
- Constraints:
  - Primary Key: `id`
  - Foreign Key: `orderid` references `Orders(orderid)`

## Meal Plans
- Fields:
  - `id`: UUID (Primary Key, auto-generated)
  - `created_at`: Timestamp with Time Zone (Default: now())
  - `week_day`: Text (Required)
  - `name`: Text (Required)
  - `ingredients`: Text
  - `creator`: UUID (Required)
  - `meal_type`: Text (Required)
  - `image`: Text
- Constraints:
  - Primary Key: `id`
  - Foreign Key: `creator` references `Users(id)`

## Orders
- Fields:
  - `orderid`: UUID (Primary Key, auto-generated)
  - `status`: Text (Required)
  - `address`: Text (Required)
  - `created_at`: Timestamp with Time Zone (Default: now())
  - `total`: Real (Required)
- Constraints:
  - Primary Key: `orderid`

## Products
- Fields:
  - `id`: UUID (Primary Key, auto-generated)
  - `name`: Text (Required)
  - `description`: Text
  - `price`: Real (Required)
  - `image`: Text
  - `nutrition`: Text
  - `category`: UUID
- Constraints:
  - Primary Key: `id`
  - Foreign Key: `category` references `Categories(id)`

## Users
- Fields:
  - `id`: UUID (Primary Key, auto-generated)
  - `name`: Text (Required)
  - `email`: Text (Required, Unique)
  - `phone`: Text
  - `isordercreatednotienabled`: Boolean (Default: false)
  - `ispromotionnotienabled`: Boolean (Default: false)
  - `isdatarefreshednotienabled`: Boolean (Default: false)
  - `address`: Text
  - `created_at`: Timestamp with Time Zone (Default: now())
- Constraints:
  - Primary Key: `id`
  - Unique: `email`