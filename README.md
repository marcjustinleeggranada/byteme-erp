# Byte Me Restaurant ERP

A procurement and inventory system for a restaurant. Staff watch stock, the manager approves purchases, and suppliers confirm and deliver orders, each in their own portal.

## What it does

- Inventory with reorder levels. Low stock raises a purchase request on its own
- Purchase requests turn into purchase orders once the manager approves them
- Supplier portal to view orders, ship them and settle delivery problems
- Receiving records that check what arrived against the order
- Notifications and an activity log for each role

## Stack

Python, Flask, SQLAlchemy. SQLite locally, PostgreSQL online.

## Run it

    pip install -r requirements.txt
    cp .env.example .env
    python app.py

The app loads demo users, items and suppliers on first start. Demo data only.
