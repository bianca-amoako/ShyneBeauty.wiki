# Architecture Overview

## System Context

ShyneBeauty is a Flask web application for skincare operations. The system targets one admin user flow (owner operations) and one customer user flow (order status visibility).

## Current Application Architecture

1. Presentation Layer: Jinja template rendering via Flask (`templates/index.html`)
2. Application Layer: route handlers and business logic in `shyne.py`
3. Data Layer: SQLAlchemy ORM models in `shyne.py` and SQL schema in `schema.sql`
4. Database: SQLite by default, configurable through `DATABASE_URL`

## Current Technical Stack

- Flask
- Flask-SQLAlchemy
- SQLAlchemy
- SQLite (default)

## Planned Functional Modules

1. Customer management
2. Product catalog and pricing
3. Ingredient inventory tracking
4. Batch production tracking
5. Order fulfillment and status updates
6. Shipment tracking
7. Reporting and export
