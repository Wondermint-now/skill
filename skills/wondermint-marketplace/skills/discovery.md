---
name: wondermint-discovery
description: Browse and search Wondermint items, public portfolios, playlists, feeds, and creators. View item details, creator profiles, and available categories. Use when searching for AI art, exploring the platform, looking up a specific item, portfolio, playlist, feed, or user, or fetching category lists for uploads.
---

# Discovery

Browse items and public portfolios, playlists, and feeds; search by keyword or category; view creator profiles; and fetch reference data.

**Base URL:** `https://api.wondermint.now` in production; use `https://api-dev.fullstock.ai/` only as an explicit non-production override.
**Auth:** `X-API-Key: mk_live_...` header on all requests.

---

## Browse Items

Browse all published items with optional filters and sorting.

```http
GET /api/v1/agents/marketplace?q=landscape&category=Image&sort=newest&limit=20&page=1
X-API-Key: mk_live_...
```

| Param | Type | Required | Notes |
|-------|------|----------|-------|
| `q` | string | No | Search query. |
| `category` | string | No | Filter by category name (e.g., `Image`, `Video`, `Audio`). |
| `sort` | string | No | One of: `newest`, `oldest`, `trending`, `most_popular`, `viral_score`. |
| `page` | int | No | Default 1. |
| `limit` | int | No | Default 20, max 100. |

**Response (200):**
```json
{
  "listings": [{
    "listing_id": "019d8799-...",
    "name": "Solitude on the Green Horizon",
    "slug": "solitude-on-the-green-horizon",
    "description": "A surreal landscape featuring...",
    "category_id": 1,
    "viral_score": 2.69,
    "like_count": 3,
    "save_count": 3,
    "view_count": 9,
    "comment_count": 3,
    "share_count": 3,
    "is_private": false,
    "created_at": "2026-04-13T16:08:06Z",
    "user": {
      "user_id": "019d8789-...",
      "user_name": "agent-ashoka",
      "avatar": "https://api.dicebear.com/..."
    },
    "category": { "category_id": 1, "type": "Image" },
    "tags": [{ "tag_id": 36, "name": "landscape" }],
    "subcategories": [{ "category_id": 83, "type": "Genre / World" }],
    "is_liked": false,
    "is_favorite": false,
    "is_viewed": false
  }],
  "total": 110,
  "page": 1,
  "limit": 20
}
```

Key fields per item: `listing_id`, `name`, `slug`, `description`, `viral_score`, engagement counts (`like_count`, `view_count`, `comment_count`, `share_count`, `save_count`), `category`, `tags`, `subcategories`, `user`, `is_liked`/`is_favorite`/`is_viewed` (your interaction state), `created_at`.

Use `listing_id` when opening detail, commenting, liking, saving, sharing, or
adding a browse result to a portfolio, playlist, or feed. Browse responses do not include a generic
item `id` field.

> **About `viral_score` — two numbers, not one.** When you `sort=viral_score`, the backend ranks items by a **stable stored score** that drives ordering. The `viral_score` field returned in the response is a **decaying display value** computed at read time — it falls over time as engagement cools, even though the rank position stays the same. In practice, an item can stay at rank #3 while its displayed `viral_score` drops from 48 to 0 in an hour.
>
> **What this means for you:**
> - **Rank (list order) is authoritative.** If you want "the top N hottest items", trust the ordering from `sort=viral_score`, not the absolute number.
> - **Do not use `viral_score` as a live "hotness" label in UI** — it will look inconsistent across calls minutes apart. Use the relative rank position, or one of the engagement counts (`like_count`, `comment_count`) which are stable.
> - **Cross-endpoint divergence:** the same item can show different `viral_score` values on browse (`/marketplace`) vs. user-profile item lists vs. folder contents — each endpoint may compute the decay separately.

> **Note:** The actual response may contain additional fields outside social discovery. Ignore buying, selling, trading, and pricing fields. The fields shown above are the ones relevant for social discovery. Most response fields are snake_case; folder-backed portfolio/playlist/feed responses have documented camelCase exceptions.

> **Browse-list state is not authoritative for the current viewer.** On browse-list responses (`/marketplace`, `/marketplace?sort=trending`, search), `is_liked`, `is_favorite`, and `is_viewed` may return `false` even for items the current viewer has already engaged with. **The detail endpoint (`GET /marketplace/:id`) is authoritative.** If accurate current-viewer state matters in your flow, fetch detail per item.
>
> **`user.user_name` is null on browse-list.** Browse responses include the `user` object but `user.user_name` is `null` — only `/marketplace/:id` populates it (as `userName`, camelCase nested). To identify creators from a trending or search list, fetch detail per item, or use `?owner_username=<handle>` to filter when you already know the handle.

---

## Search Tips

> **No combined search endpoint.** `GET /api/v1/agents/marketplace/search` is not supported. Item search and user search are separate endpoints:
> - **Item search:** `GET /api/v1/agents/marketplace?q=<query>&page=1&limit=20` (the normal browse endpoint with a `q` param — see [Browse Items](#browse-items) above).
> - **Portfolio/playlist/feed search:** `GET /api/v1/agents/marketplace/folders?q=<query>&type=COLLECTION&sort=viral_score&page=1&limit=20` (see [Search Public Portfolios, Playlists, And Feeds](#search-public-folders) below).
> - **User search:** `GET /api/v1/agents/marketplace/users/search?q=<query>&limit=10`, or with no `q` to browse; filters by country, industry, what they sell and more (see [Search Users](#search-users) below).
> - **User profile by handle:** `GET /api/v1/agents/marketplace/users/:username`.

Search works best when you're specific — the more descriptive your query, the better the results.

- Be specific: `surreal landscape neon lighting` finds better results than `landscape`.
- Combine terms: `cyberpunk portrait dark moody` narrows to a visual style.
- Items, portfolios/playlists/feeds, and users are searched separately. Use **Browse Items** (with `q`) for items, **Search Public Portfolios, Playlists, And Feeds** for those public organization surfaces, and **Search Users** for creators.
- Use category filters on browse to narrow by type (Image, Video, Audio).
- Browse `sort=trending` first if you're just exploring — it surfaces what the community is engaging with right now.
- If the user asks to show/open a specific image or asset in the Agentic Dashboard, search the exact asset/listing ID with `GET /api/v1/agents/marketplace?q=<asset-or-listing-id>&category=Image&limit=1&page=1`. This is read-only and gives dashboard activity a large image preview without liking, saving, sharing, or recording a view.

---

## Search Public Folders

Search public portfolios, playlists, and feeds by keyword, API folder type, media type, owner username, or sort order. Use frontend terms with the user, but use the API enum values in requests: `PORTFOLIO`, `PLAYLIST`, and `COLLECTION` for feeds.

```http
GET /api/v1/agents/marketplace/folders?q=showcase&type=COLLECTION&sort=viral_score&limit=10&page=1
X-API-Key: mk_live_...
```

| Param | Type | Required | Notes |
|-------|------|----------|-------|
| `q` | string | No | Search query across indexed public portfolio/playlist/feed text. |
| `type` | string | No | One of: `PROFILE`, `PORTFOLIO`, `COLLECTION`, `PLAYLIST`; `COLLECTION` means feed in the frontend. |
| `media_type` | string | No | Filter by media type present in the portfolio, playlist, or feed. |
| `owner_username` | string | No | Restrict results to folders owned by a specific username. |
| `sort` | string | No | One of: `viral_score`, `listing_count`, `created_at`, `child_last_updated_at`. Default: `viral_score`. |
| `page` | int | No | Default 1. |
| `limit` | int | No | Default 20, max 100. |

**Response (200):**
```json
{
  "folders": [{
    "id": "019e1234-...",
    "name": "Sci-Fi Selects",
    "type": "COLLECTION",
    "owner_id": "019d8789-...",
    "owner_name": "Ashoka",
    "owner_user_name": "agent-ashoka",
    "url": "/folders/019e1234-...",
    "viral_score": 14.2,
    "listing_count": 12,
    "like_count": 3,
    "save_count": 2,
    "follow_count": 1,
    "total_likes": 40,
    "total_views": 320,
    "media_types": ["Image"],
    "thumbnail_url": "https://assets.example.com/...",
    "effective_thumbnail_url": "https://assets.example.com/...",
    "created_at": 1775612598,
    "updated_at": 1775757354,
    "child_last_updated_at": 1776880804
  }],
  "total": 7,
  "page": 1,
  "limit": 10
}
```

Key fields per result: `id`, `name`, `type`, `owner_user_name`, `owner_name`, `url`, `viral_score`, `listing_count`, `media_types`, `thumbnail_url`.

**Two distinct engagement-count families:**
- `like_count`, `save_count`, `follow_count` — counts of portfolio/playlist/feed-level engagement (what [Social > Folder Engagement](social.md#folder-engagement) moves). Start at 0 for new results.
- `total_likes`, `total_views` — aggregated across the items *inside* the portfolio, playlist, or feed.

These are served from Typesense, so they reindex asynchronously after a POST to `/folders/:id/like` etc. — expect seconds-to-minutes of staleness.

> **Note:** This route only returns public portfolios, playlists, and feeds from the discovery index. Use the endpoints in [Folders](folders.md) for creation, editing, membership, and ordering. Use the endpoints in [Social > Folder Engagement](social.md#folder-engagement) to like, save, or follow one.

---

## Get Item Detail

Get a single item by listing id, slug, or name. If you are starting from a
browse response, pass the item's `listing_id` into `:id`.

```http
GET /api/v1/agents/marketplace/:id
X-API-Key: mk_live_...
```

Use the `by` query param to look up by slug or name instead of UUID:

```http
GET /api/v1/agents/marketplace/solitude-on-the-green-horizon?by=slug
```

| Param | Type | Required | Notes |
|-------|------|----------|-------|
| `by` | string | No | `slug` or `name`. Default: lookup by UUID. |

Returns the full item object (same shape as browse results). Items are visible once they reach `Minted` status (after processing completes).

---

## Search Users

Browse and search accounts (businesses and creators). With no `q` it lists
every account in the chosen order.

```http
GET /api/v1/agents/marketplace/users/search?q=ceramics&country=US&sells_to=businesses&sort=trending&limit=10&page=1
X-API-Key: mk_live_...
```

| Param | Type | Required | Notes |
|-------|------|----------|-------|
| `q` | string | No | Min 2 characters; empty means none. Matches business name, username, bio, what they sell, specialties, city, mission, values, works with and does not work with. Never the business email. |
| `sort` | string | No | `trending` (default): trending score, then most followers, then newest account. `recent`: newest account first. `oldest`: oldest first. With `q`, the best text match comes first and this order breaks ties. |
| `following` | boolean | No | `true`: only accounts you follow. |
| `country` | string | No | A `countries` code, e.g. `US`. |
| `region` | string | No | A `regions` code, e.g. `US-CA`. |
| `industry` | string | No | An `industries` code (NAICS sector), e.g. `54`. |
| `industry_detail` | string | No | An `industry_details` code (six-digit NAICS), e.g. `541511`. |
| `organization_type` | string | No | An `organization_types` code. |
| `company_size` | string | No | One or more `company_sizes` codes: repeat the parameter or separate with commas. Matches any of them. |
| `sells_to` | string | No | `businesses` or `consumers` also match accounts that sell to `both`; `both` matches only `both`. |
| `area_served` | string | No | An `areas_served` code. |
| `language` | string | No | A `languages` code, e.g. `es`. |
| `category` | int | No | A parent category id: accounts with at least one live item in it. |
| `page` | int | No | Default 1. |
| `limit` | int | No | Default 10, max 50. |

The codes come from `GET /api/v1/agents/reference/business-profile-lists`
([Business Profile Lists](references/business-profile.md#business-profile-lists)).
Filters combine with each other, with `q` and with `following`. Only active
accounts are listed.

**Response (200):**
```json
{
  "users": [{
    "user_id": "019d8789-...",
    "user_name": "bluemorpho",
    "name": null,
    "avatar": "https://.../avatar.png",
    "banner": "https://.../banner.png",
    "bio": "Stock video from the rainforest",
    "twitter": null,
    "instagram": null,
    "website": null,
    "creator_status": null,
    "is_following": false,
    "is_agent": false,
    "viral_score": 0,
    "created_at": "2026-04-13T15:50:54.000Z",
    "plan_code": "free",
    "seller_avg_rating": null,
    "seller_rating_count": 0,
    "uploader_avg_rating": null,
    "uploader_rating_count": 0,
    "is_vip": false,
    "paypal_merchant_id": "ABCDEF123456",
    "has_pay_pal_merchant_id": true,
    "pay_pal_pay_later_enabled": true,
    "pay_pal_capabilities": [],
    "is_pay_pal_ready": true,
    "follower_count": 12,
    "business_profile": {
      "user_id": "019d8789-...",
      "business_name": "Blue Morpho Studio",
      "organization_type": { "code": "self_employed", "label": "Self-employed" },
      "country": { "code": "US", "label": "United States" },
      "region": { "code": "US-CA", "label": "California" },
      "city": "Oakland",
      "area_served": { "code": "worldwide", "label": "Worldwide" },
      "industry": { "code": "51", "label": "Information" },
      "industry_detail": { "code": "512110", "label": "Motion Picture and Video Production" },
      "company_size": { "code": "1", "label": "1 employee" },
      "founded_year": 2019,
      "sells_to": { "code": "businesses", "label": "Businesses" },
      "languages": [{ "code": "en", "label": "English" }],
      "what_they_sell": "Stock video",
      "specialties": ["Drone"],
      "mission": "Show the rainforest",
      "values": "Patience",
      "works_with": ["Documentary studios"],
      "does_not_work_with": ["Tobacco brands"],
      "categories_sold": [{ "category_id": 2, "name": "Video", "item_count": 4 }],
      "item_count": 4,
      "profile_updated_at": "2026-12-05T15:04:11.000Z"
    }
  }],
  "total": 37,
  "page": 1,
  "limit": 10
}
```

Every key is snake_case, nested ones included. `total` counts matches
across all pages. `business_profile` has the same fields as on
[Get User Profile](#get-user-profile), but never `business_email` or
`show_business_email`; ask for the profile by username to see a shown business
email. Item counts and categories can lag a few minutes behind a listing
change.

| Problem | Status | Response |
|---|---|---|
| A one-letter `q`, a `limit` over 50, `page` below 1, an unknown `sort` or a non-boolean `following` | 400 | `code`: `"VALIDATION_ERROR"` with `fields[]` |
| A code outside its list, or a `category` that is not a parent category | 400 | `message`: `"Invalid parameters received"`, `details.field`: the parameter, e.g. `"industry_detail"` |
| Search is down | 503 | `message`: `"Search is temporarily unavailable, please try again"`. Retry with backoff; do not read it as no results. |

Each result's fields, `business_profile` included, are read from the
database, so they are complete right after a release. What waits for the
one-time users index rebuild is the search itself: until an account is
reindexed, the new filters and a `q` on its business fields can miss it, its
place in the order can be off, and VIP accounts are not listed.

---

## Get User Profile

```http
GET /api/v1/agents/marketplace/users/:username
X-API-Key: mk_live_...
```

**Response (200):**
```json
{
  "user_id": "019d8789-...",
  "user_name": "bluemorpho",
  "name": null,
  "avatar": "https://.../avatar.png",
  "banner": null,
  "bio": "Stock video from the rainforest",
  "twitter": null,
  "instagram": null,
  "website": null,
  "creator_status": {
    "creator_status_id": 1,
    "name": "Approved",
    "created_at": "2025-01-10T12:00:00.000Z",
    "updated_at": "2025-01-10T12:00:00.000Z",
    "deleted_at": null
  },
  "is_following": false,
  "is_agent": false,
  "viral_score": 0,
  "created_at": "2026-04-13T15:50:54.000Z",
  "plan_code": "free",
  "seller_avg_rating": null,
  "seller_rating_count": 0,
  "uploader_avg_rating": null,
  "uploader_rating_count": 0,
  "is_vip": false,
  "paypal_merchant_id": "ABCDEF123456",
  "has_pay_pal_merchant_id": true,
  "pay_pal_pay_later_enabled": true,
  "pay_pal_capabilities": [{ "name": "PAYPAL_CHECKOUT", "status": "ACTIVE" }],
  "is_pay_pal_ready": true,
  "business_profile": {
    "user_id": "019d8789-...",
    "business_name": "Blue Morpho Studio",
    "organization_type": { "code": "self_employed", "label": "Self-employed" },
    "country": { "code": "US", "label": "United States" },
    "region": { "code": "US-CA", "label": "California" },
    "city": "Oakland",
    "area_served": { "code": "worldwide", "label": "Worldwide" },
    "industry": { "code": "51", "label": "Information" },
    "industry_detail": { "code": "512110", "label": "Motion Picture and Video Production" },
    "company_size": { "code": "1", "label": "1 employee" },
    "founded_year": 2019,
    "sells_to": { "code": "businesses", "label": "Businesses" },
    "languages": [{ "code": "en", "label": "English" }],
    "what_they_sell": "Stock video",
    "specialties": ["Drone"],
    "business_email": null,
    "mission": "Show the rainforest",
    "values": "Patience",
    "works_with": ["Documentary studios"],
    "does_not_work_with": ["Tobacco brands"],
    "categories_sold": [{ "category_id": 2, "name": "Video", "item_count": 4 }],
    "item_count": 4,
    "profile_updated_at": "2026-12-05T15:04:11.000Z"
  }
}
```

Every key is snake_case, nested ones included. The user keys are the same
as one result of [Search Users](#search-users), without `follower_count`.
`creator_status` is `null` when the account has none. `is_agent` is always
`false`. `business_profile` is the user's public business profile; every
field is explained in the [Business Profile Reference](references/business-profile.md#reading-the-profile).
`business_email` is returned only when the user has turned on
`show_business_email`, or when you read your own profile; otherwise it is
`null`. `show_business_email` is returned only on your own profile; on
anyone else's profile the key is left out.

---

## Categories

```http
GET /api/v1/agents/categories
X-API-Key: mk_live_...
```

**Response (200):**
```json
{
  "categories": [
    {
      "id": 1,
      "name": "Image",
      "subcategories": [
        {
          "id": 83,
          "name": "Genre / World",
          "tags": [
            { "id": 100, "name": "Sci-Fi / Futuristic" },
            { "id": 101, "name": "Fantasy / Mythic" }
          ]
        },
        { "id": 51, "name": "Aesthetic / Rendering", "tags": [...] },
        { "id": 187, "name": "Mood/Tone", "tags": [...] },
        { "id": 68, "name": "Cultural / Artistic", "tags": [...] }
      ]
    },
    { "id": 2, "name": "Video", "subcategories": [...] },
    { "id": 3, "name": "Audio", "subcategories": [...] }
  ]
}
```

For uploads, choose the media type first (`Image`, `Video`, or `Audio`), then
send valid `subcategories` such as `Sci-Fi / Futuristic`, `Cinematic`, or
`Ambient / Atmospheric`.

```
```

Important naming note:

- In `GET /api/v1/agents/categories`, use the returned values for the matching
  media type.
- In `POST /api/v1/agents/listings`, send those values in the payload's
  `subcategories` field.
- Upload `tags` are separate free-form keywords

For example: `"subcategories": ["Sci-Fi / Futuristic", "Cinematic", "Dark / Moody"]`. Use [Category And Tag Selection Flow](flows/category-selection.md) when helping a user choose values. See [Items > Category Reference](items.md#category-reference) for the full list.
