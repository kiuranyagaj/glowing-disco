# TODO - Afya1 Mongo persistence

- [x] Understand current app architecture (frontend + backend + Orval client)
- [x] Replace in-memory `PROVIDERS` with MongoDB-backed providers (seed initial provider list)
- [x] Replace in-memory `bookings: []` with MongoDB-backed bookings
- [x] Replace in-memory `payments Map` with MongoDB-backed payments
- [x] Replace hard-coded `stats` with Mongo-derived counts
- [x] Ensure Mongo connection is used consistently across routes

**Note:** The bcryptjs type declaration error (TS7016) is pre-existing and unrelated to MongoDB changes. The MongoDB integration is complete.

## Summary of Changes

### `src/lib/seed.ts`
- Completed the seed data with all 10 providers from the original in-memory array
- Added `seedProviders()` function that inserts providers into MongoDB if collection is empty

### `src/index.ts`
- Added `seedProviders()` call on startup after MongoDB connection

### `src/routes/providers.ts`
- Replaced in-memory `PROVIDERS` array with MongoDB queries
- Uses `$or` with `$regex` for search functionality
- Filters by `type`, `availability`, and `rating` directly in MongoDB

### `src/routes/payments.ts`
- Replaced in-memory `Map` with MongoDB `payments` collection
- STK push now inserts payment records to DB
- Callback updates existing records via `updateOne`
- Status endpoint reads from and updates DB

### `src/routes/stats.ts`
- Derives stats from actual MongoDB counts:
  - `verifiedProviders` - counts providers with `isVerified: true`
  - `topRatedCount` - counts providers with `rating >= 4.9`
  - `totalBookings` - counts all bookings