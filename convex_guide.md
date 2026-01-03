# Convex Development Guide

> Official Convex guidelines + real-world optimization patterns.

---

## Part 1: Official Convex Guidelines

### Function Syntax

Always use the new function syntax with `args`, `returns`, and `handler`:

```typescript
import { query, mutation, action } from "./_generated/server";
import { v } from "convex/values";

export const myQuery = query({
  args: { id: v.id("users") },
  returns: v.object({ name: v.string() }),
  handler: async (ctx, args) => {
    const user = await ctx.db.get(args.id);
    return { name: user?.name ?? "Unknown" };
  },
});

// Use v.null() for void returns
export const myMutation = mutation({
  args: { id: v.id("users") },
  returns: v.null(),
  handler: async (ctx, args) => {
    await ctx.db.delete(args.id);
    return null;
  },
});
```

### HTTP Endpoints

HTTP endpoints are defined in `convex/http.ts` with `httpAction`:

```typescript
import { httpRouter } from "convex/server";
import { httpAction } from "./_generated/server";

const http = httpRouter();

http.route({
  path: "/webhook",
  method: "POST",
  handler: httpAction(async (ctx, req) => {
    const body = await req.json();
    return new Response("OK", { status: 200 });
  }),
});

export default http;
```

### Convex Types & Validators

| Type | TypeScript | Validator | Notes |
|------|------------|-----------|-------|
| Id | `string` | `v.id(tableName)` | Document reference |
| Null | `null` | `v.null()` | Use for void returns |
| Int64 | `bigint` | `v.int64()` | -2^63 to 2^63-1 |
| Float64 | `number` | `v.number()` | IEEE-754 double |
| Boolean | `boolean` | `v.boolean()` | |
| String | `string` | `v.string()` | UTF-8, max 1MB |
| Bytes | `ArrayBuffer` | `v.bytes()` | Max 1MB |
| Array | `Array` | `v.array(values)` | Max 8192 items |
| Object | `Object` | `v.object({...})` | Max 1024 entries |
| Record | `Record` | `v.record(keys, values)` | Dynamic keys |

**Discriminated Unions:**
```typescript
v.union(
  v.object({ kind: v.literal("error"), message: v.string() }),
  v.object({ kind: v.literal("success"), value: v.number() })
)
```

### Function Registration

| Type | Use For | Import From |
|------|---------|-------------|
| `query` | Public read operations | `./_generated/server` |
| `mutation` | Public write operations | `./_generated/server` |
| `action` | Public external API calls | `./_generated/server` |
| `internalQuery` | Private read operations | `./_generated/server` |
| `internalMutation` | Private write operations | `./_generated/server` |
| `internalAction` | Private external API calls | `./_generated/server` |

### Function Calling

```typescript
// From mutations/actions - call queries
const user = await ctx.runQuery(api.users.get, { id: userId });

// From actions - call mutations
await ctx.runMutation(api.users.update, { id: userId, name: "New" });

// From actions - call other actions (only if crossing runtimes)
await ctx.runAction(api.external.sendEmail, { to: email });
```

**Important:** When calling functions in the same file, add type annotations:
```typescript
const result: string = await ctx.runQuery(api.example.myQuery, { id });
```

### Function References

```typescript
// Public functions - use `api` object
import { api } from "./_generated/api";
api.users.get  // convex/users.ts → export const get

// Internal functions - use `internal` object
import { internal } from "./_generated/api";
internal.users.getInternal  // convex/users.ts → export const getInternal (internalQuery)
```

### Schema Definition

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  users: defineTable({
    name: v.string(),
    email: v.string(),
    role: v.union(v.literal("user"), v.literal("admin")),
  })
    .index("by_email", ["email"])
    .index("by_role", ["role"]),
});
```

**System Fields (auto-added):**
- `_id` - `v.id(tableName)` - Document ID
- `_creationTime` - `v.number()` - Creation timestamp

### Query Guidelines

> **Important:** Always use `.withIndex()` instead of `.filter()` - see [Part 2: Query Optimization](#part-2-query-optimization) for details.

```typescript
// Get single document by ID
const user = await ctx.db.get(userId);

// Get unique document (throws if multiple)
const user = await ctx.db.query("users")
  .withIndex("by_email", q => q.eq("email", email))
  .unique();

// Ordering (default: ascending _creationTime)
.order("asc")  // or "desc"
```

### Mutation Guidelines

```typescript
// Insert
const id = await ctx.db.insert("users", { name: "John", email: "john@example.com" });

// Patch (shallow merge)
await ctx.db.patch(userId, { name: "Jane" });

// Replace (full replacement)
await ctx.db.replace(userId, { name: "Jane", email: "jane@example.com", role: "admin" });

// Delete
await ctx.db.delete(userId);

// Note: Queries don't support .delete() - collect and delete individually
const toDelete = await ctx.db.query("logs").collect();
for (const doc of toDelete) {
  await ctx.db.delete(doc._id);
}
```

### Action Guidelines

```typescript
// Add "use node"; for Node.js built-in modules
"use node";

import { action } from "./_generated/server";

export const sendEmail = action({
  args: { to: v.string(), subject: v.string() },
  returns: v.null(),
  handler: async (ctx, args) => {
    // ❌ Actions cannot access ctx.db
    // ✅ Call queries/mutations instead
    const user = await ctx.runQuery(api.users.get, { email: args.to });

    // External API call
    await fetch("https://api.email.com/send", { ... });
    return null;
  },
});
```

### Pagination

```typescript
import { paginationOptsValidator } from "convex/server";

export const listMessages = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("messages")
      .order("desc")
      .paginate(args.paginationOpts);
  },
});

// Returns: { page: Doc[], isDone: boolean, continueCursor: string }
```

### Cron Jobs

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

crons.interval("cleanup", { hours: 1 }, internal.tasks.cleanup, {});
crons.cron("daily-report", "0 9 * * *", internal.reports.generate, {});

export default crons;
```

### File Storage

```typescript
// Generate upload URL
const uploadUrl = await ctx.storage.generateUploadUrl();

// Get download URL (returns null if not found)
const url = await ctx.storage.getUrl(storageId);

// Get file metadata from system table
const metadata = await ctx.db.system.get(storageId);
// { _id, _creationTime, contentType, sha256, size }
```

---

## Part 2: Query Optimization

### Always Use `.withIndex()` Instead of `.filter()`

```typescript
// ❌ BAD - Table scan, then filter in memory
const admins = await ctx.db
  .query("users")
  .filter((q) => q.eq(q.field("role"), "admin"))
  .take(50);

// ✅ GOOD - Direct index lookup
const admins = await ctx.db
  .query("users")
  .withIndex("by_role", (q) => q.eq("role", "admin"))
  .take(50);
```

### Use Composite Indexes for Multi-Field Queries

```typescript
// Schema definition
posts: defineTable({...})
  .index("by_status_category_date", ["status", "category", "publishedAt"])

// Query using all three fields efficiently
const posts = await ctx.db
  .query("posts")
  .withIndex("by_status_category_date", (q) =>
    q
      .eq("status", "published")
      .eq("category", "tech")
      .gt("publishedAt", Date.now())
  )
  .take(20);
```

### Index Field Order Matters

Convex indexes work left-to-right. Range operators (`gt`, `gte`, `lt`, `lte`) only work on the **last** field:

```typescript
// ✅ GOOD - Range on last field
.withIndex("by_status_category_date", (q) =>
  q.eq("status", "published")   // exact match
   .eq("category", "tech")      // exact match
   .gt("publishedAt", now)      // range on last field
)

// ❌ BAD - Can't do range on middle field
// Put range field LAST in your index
```

### Don't Chain `.filter()` After `.withIndex()`

```typescript
// ❌ BAD - Index then filter defeats the purpose
const order = await ctx.db
  .query("orders")
  .withIndex("by_customer", (q) => q.eq("customerId", userId))
  .filter((q) => q.eq(q.field("productId"), productId))
  .first();

// ✅ GOOD - Use composite index
const order = await ctx.db
  .query("orders")
  .withIndex("by_customer_and_product", (q) =>
    q.eq("customerId", userId).eq("productId", productId)
  )
  .first();
```

---

## Part 3: N+1 Query Prevention

### Identify the Pattern

```typescript
// ❌ BAD - N+1 pattern (1 query + N queries in loop)
for (const order of orders) {
  const product = await ctx.db.get(order.productId); // Called N times!
}
```

### Fix with Batch Fetching

```typescript
// ✅ GOOD - Batch fetch pattern (2 queries total)
const productIds = [...new Set(orders.map(o => o.productId).filter(Boolean))];
const products = await Promise.all(productIds.map(id => ctx.db.get(id)));
const productMap = new Map(
  products.filter(Boolean).map(p => [p._id, p])
);

// Now use the map for O(1) lookups
for (const order of orders) {
  const product = productMap.get(order.productId);
}
```

### Create Reusable Batch Helpers

```typescript
// lib/batch_utils.ts
async function batchFetch<T>(
  ctx: QueryCtx,
  ids: Id<any>[]
): Promise<Map<string, T>> {
  const uniqueIds = [...new Set(ids.filter(Boolean))];
  const results = await Promise.all(uniqueIds.map(id => ctx.db.get(id)));
  return new Map(
    results.filter(Boolean).map(doc => [doc._id, doc as T])
  );
}

// Usage
const userMap = await batchFetch<User>(ctx, userIds);
```

---

## Part 4: Pagination Best Practices

### Avoid Double-Fetching

```typescript
// ❌ BAD - Fetches everything twice
const allOrders = await ctx.db.query("orders").collect(); // Fetch 1
const totalCount = allOrders.length;
const orders = await ctx.db.query("orders").take(10); // Fetch 2

// ✅ GOOD - Single fetch, slice for pagination
const allOrders = await ctx.db
  .query("orders")
  .withIndex("by_customer", (q) => q.eq("customerId", userId))
  .collect();

const totalCount = allOrders.length;
const paginatedOrders = allOrders.slice(offset, offset + limit);
```

### Use Convex Pagination for Large Datasets

```typescript
// For truly large datasets, use cursor-based pagination
export const listItems = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("items")
      .withIndex("by_created_at")
      .order("desc")
      .paginate(args.paginationOpts);
  },
});
```

---

## Part 5: Admin/Dashboard Optimization

### Extract Hydration Logic into Helper Functions

When enriching data with related entities (author names, stats, etc.), extract the logic into reusable helper functions:

```typescript
/**
 * Helper function to hydrate items with all related data
 */
async function buildItemDetails(
  ctx: QueryCtx,
  items: ItemDocument[]
) {
  const itemIds = items.map((i) => i._id);
  const authorIds = items.map((i) => i.authorId);

  // Fetch all related data in parallel
  const [authorMap, statsMap] = await Promise.all([
    batchFetchUsers(ctx, authorIds),
    batchFetchStats(ctx, itemIds),
  ]);

  // Collect all user IDs needed (creators + modifiers)
  const editorIds = items.flatMap((i) =>
    [i.createdBy, i.lastModifiedBy].filter(Boolean)
  ) as Id<"users">[];
  const editorMap = await batchFetchUsers(ctx, editorIds);

  // Map items with all enriched data
  return items.map((item) => ({
    ...item,
    authorName: authorMap.get(item.authorId)?.name || "Unknown",
    createdByName: editorMap.get(item.createdBy)?.name || "Unknown",
    lastModifiedByName: editorMap.get(item.lastModifiedBy)?.name || "Unknown",
    viewCount: statsMap[item._id]?.views || 0,
  }));
}
```

### Batch Fetch Multiple User Types

When displaying creator/modifier names in admin views, batch fetch all users upfront:

```typescript
// ❌ BAD - N+1 for each creator and modifier
for (const item of items) {
  const creator = await ctx.db.get(item.createdBy);       // N queries
  const modifier = await ctx.db.get(item.lastModifiedBy); // N more queries
}

// ✅ GOOD - Single batch fetch for all users
async function batchFetchUsers(ctx: QueryCtx, userIds: Id<"users">[]) {
  const uniqueUserIds = [...new Set(userIds.filter(Boolean))];
  const userMap = new Map();

  const userResults = await Promise.all(
    uniqueUserIds.map(async (id) => ({ id, user: await ctx.db.get(id) }))
  );

  userResults.forEach(({ id, user }) => {
    if (user) userMap.set(id, user);
  });

  return userMap;
}

// Usage: collect all user IDs first
const userIds = items.flatMap((i) =>
  [i.createdBy, i.lastModifiedBy].filter(Boolean)
) as Id<"users">[];
const userMap = await batchFetchUsers(ctx, userIds);
```

### Use Parallel Fetching with Promise.all

When fetching independent data sources, always use `Promise.all`:

```typescript
// ❌ BAD - Sequential fetching
const authorMap = await batchFetchUsers(ctx, authorIds);
const statsMap = await batchFetchStats(ctx, itemIds);
const categoryMap = await batchFetchCategories(ctx, categoryIds);
// Total time = T1 + T2 + T3

// ✅ GOOD - Parallel fetching for independent queries
const [authorMap, statsMap, categoryMap] = await Promise.all([
  batchFetchUsers(ctx, authorIds),
  batchFetchStats(ctx, itemIds),
  batchFetchCategories(ctx, categoryIds),
]);
// Total time = max(T1, T2, T3)
```

### Server-Side Pagination for Admin Lists

For admin dashboards with potentially large datasets, use Convex's built-in pagination:

```typescript
// Backend: Paginated query with filters
import { paginationOptsValidator, paginationResultValidator } from "convex/server";

export const listItemsForAdminPaginated = query({
  args: {
    paginationOpts: paginationOptsValidator,
    status: v.optional(v.union(v.literal("draft"), v.literal("published"))),
    category: v.optional(v.string()),
  },
  returns: paginationResultValidator(
    v.object({
      ...ItemDocumentValidator.fields,
      authorName: v.string(),
      viewCount: v.number(),
    })
  ),
  handler: async (ctx, args) => {
    let itemsQuery = ctx.db.query("items");

    // Use composite index for filter combinations
    if (args.status && args.category) {
      itemsQuery = itemsQuery.withIndex("by_status_and_category", (q) =>
        q.eq("status", args.status).eq("category", args.category)
      );
    } else if (args.status) {
      itemsQuery = itemsQuery.withIndex("by_status", (q) =>
        q.eq("status", args.status)
      );
    }

    const page = await itemsQuery.order("desc").paginate(args.paginationOpts);
    const itemsWithDetails = await buildItemDetails(ctx, page.page);

    return { ...page, page: itemsWithDetails };
  },
});
```

### Frontend: Use usePaginatedQuery

```typescript
// Frontend hook for paginated admin data
import { usePaginatedQuery } from "convex/react";

export function useAdminItems(options = {}) {
  const { status, category, pageSize = 20 } = options;

  const { results, status: paginationStatus, loadMore, isLoading } = usePaginatedQuery(
    api.items.listItemsForAdminPaginated,
    { status, category },
    { initialNumItems: pageSize }
  );

  return {
    items: results,
    isLoading,
    hasMore: paginationStatus === "CanLoadMore",
    loadMore: () => {
      if (paginationStatus === "CanLoadMore") {
        loadMore(pageSize);
      }
    },
  };
}
```

### Add Composite Indexes for Filter Combinations

When admin views filter by multiple fields, add composite indexes:

```typescript
// schema.ts
items: defineTable({...})
  .index("by_status", ["status"])
  .index("by_category", ["category"])
  .index("by_status_and_category", ["status", "category"])  // Composite for combined filters
```

---

## Quick Reference

### Common Index Patterns

| Query Pattern | Index Needed |
|---------------|--------------|
| Filter by single field | `by_fieldName` |
| Filter by two fields | `by_field1_and_field2` |
| Filter + sort by different field | Include sort field in composite index |
| Range query (dates, numbers) | Put range field **last** in composite index |

### Checklist Before Deploying

- [ ] Does this query use `.withIndex()` instead of `.filter()`?
- [ ] If filtering on multiple fields, is there a composite index?
- [ ] Is there any loop that calls `ctx.db.get()` or `ctx.db.query()`?
- [ ] For pagination, am I avoiding double-fetching?
- [ ] Are range operations on the last field of the index?
- [ ] Do all functions have `args` and `returns` validators?
- [ ] Am I using `v.null()` for void returns?
- [ ] For admin views with related data, is hydration logic in a helper function?
- [ ] Are independent data fetches wrapped in `Promise.all`?
- [ ] For large lists, am I using `usePaginatedQuery` on frontend?

---

## Common Gotchas

| Issue | Solution |
|-------|----------|
| N+1 queries | Batch fetch: collect IDs → Promise.all → Map |
| Private functions exposed | Use `internalQuery/Mutation/Action` |
| Function refs undefined | Import `api` or `internal` from `_generated/api` |
| Void return type error | Use `returns: v.null()` |
| `v.bigint()` deprecated | Use `v.int64()` instead |
| `v.map()`/`v.set()` | Not supported - use `v.record()` or `v.array()` |
| Actions accessing db | Actions can't use `ctx.db` - call queries/mutations |
| Cron not running | Must export `crons` as default |
| Slow admin page loads | Extract hydration into helper, use `Promise.all`, add composite indexes |
| Admin list loads everything | Use `usePaginatedQuery` + paginated backend query |
