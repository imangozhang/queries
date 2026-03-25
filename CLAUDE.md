# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

E-commerce data utilities with SQLite query functions using TypeScript.

## Database Schema

12 tables: customers, addresses, categories, products, inventory, warehouses, orders, order_items, reviews, customer_segments, promotions, customer_activity_log. See `src/schema.ts` for definitions.

## Development Commands

```bash
npm run setup          # Install dependencies and init settings
npm run sdk            # Run sdk.ts with tsx
npx tsc --noEmit       # Type check without emitting
npx tsc                # Compile to ./dist
```

## Query Pattern

All queries use the `sqlite` package with async/await. `db.get()` and `db.all()` return Promises directly.

```typescript
import { Database } from "sqlite";

export async function getCustomerByEmail(db: Database, email: string): Promise<any> {
  const query = `SELECT * FROM customers WHERE email = ?`;
  return await db.get(query, [email]);
}

export async function fetchActiveCustomers(db: Database): Promise<any[]> {
  const query = `SELECT * FROM customers WHERE status = 'active'`;
  return await db.all(query);
}
```

## Critical Guidance

- All database queries must be written in `./src/queries/`
- Use parameterized queries (`?` placeholders) to prevent SQL injection
- Define TypeScript interfaces for return types when the shape is known
