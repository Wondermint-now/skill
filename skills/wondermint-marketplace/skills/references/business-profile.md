# Business Profile Reference

Every account can hold one optional business profile: what kind of
organization it is, where it is, its industry and size, what it sells and who
it wants to work with. Anyone with an API key can read it. Only the owner can
change it.

- Read it as the `business_profile` object on
  [`GET /api/v1/agents/me`](../auth.md#get-profile),
  [`PATCH /api/v1/agents/profile`](../auth.md#update-profile) and
  [`GET /api/v1/agents/marketplace/users/:username`](../discovery.md#get-user-profile).
- Change it by sending `business_profile` in
  [`PATCH /api/v1/agents/profile`](../auth.md#update-profile).
- Read the accepted list values from
  [`GET /api/v1/agents/reference/business-profile-lists`](#business-profile-lists).

Ask the user for approval before changing their business profile. It is
public, apart from the business email.

---

## Fields

All fields are optional. List fields take a code from the matching list; text
is trimmed, and an empty string is saved as `null`.

| Field | Type | Rule |
|---|---|---|
| `business_name` | string | Up to 100 characters. The public name of the business; Wondermint shows the username when it is empty. Separate from the private account `name`. |
| `organization_type` | code | One of [`organization_types`](#organization_types). |
| `country` | code | ISO 3166-1 two-letter code from [`countries`](#countries), upper case (`PE`, `US`). |
| `region` | code | ISO 3166-2 code from [`regions`](#regions) (`US-CA`). Must belong to `country`, so it needs `country`. |
| `city` | string | Up to 100 characters. |
| `area_served` | code | One of [`areas_served`](#areas_served). |
| `industry` | code | One of the 20 NAICS 2022 sectors in [`industries`](#industries) (`54`, `31-33`). |
| `industry_detail` | code | A six-digit NAICS 2022 code from [`industry_details`](#industry_details) (`541511`). Must belong to `industry`, so it needs `industry`. |
| `company_size` | code | One of [`company_sizes`](#company_sizes). |
| `founded_year` | integer | Four digits, not later than the current year. |
| `sells_to` | code | One of [`sells_to`](#sells_to). |
| `languages` | array of codes | Up to 10 ISO 639-1 codes from [`languages`](#languages) (`en`, `es`). Repeated codes are saved once. |
| `what_they_sell` | string | Up to 500 characters. |
| `specialties` | array of strings | Up to 20 tags of up to 50 characters, in the business's own words. Repeats are saved once, ignoring case; empty tags are dropped. |
| `business_email` | string | A valid contact email, up to 254 characters. Separate from the login email. See [Business Email](#business-email). |
| `mission` | string | Up to 500 characters. |
| `values` | string | Up to 500 characters. |
| `works_with` | array of strings | Up to 10 lines of up to 200 characters: "I will only do business with...". |
| `does_not_work_with` | array of strings | Up to 10 lines of up to 200 characters: "I will not do business with...". |
| `show_business_email` | boolean | Whether logged-in accounts may see `business_email`. `false` until the owner turns it on. |

Fields worked out by Wondermint. They are read-only; sending one is refused.

| Field | Type | Meaning |
|---|---|---|
| `categories_sold` | array | Each parent category in which the account has live listings: `{ "category_id", "name", "item_count" }`, largest first. Worked out when the profile is read. |
| `item_count` | integer | Total of those live listings. |
| `profile_updated_at` | string or null | ISO 8601 time the owner last changed a profile field. Changing only `show_business_email` does not move it. `null` until the first change. |

A listing counts in `categories_sold` and `item_count` only when the account
created it, still holds it, and it is live: visible to other accounts and not
removed, hidden, private or still processing. Items the account bought never
count, and a listing stops counting for the seller once it is sold.

---

## Reading The Profile

`business_profile` has the same shape on all three routes. List fields come
back as `{ "code", "label" }` with an English label, or `null` when not set.
An account with no profile returns every field it fills in empty (`null`,
`[]`, or `false` for the owner's `show_business_email`).

```json
{
  "business_profile": {
    "user_id": "019d8789-...",
    "business_name": "Blue Morpho Studio",
    "organization_type": { "code": "self_employed", "label": "Self-employed" },
    "country": { "code": "US", "label": "United States" },
    "region": { "code": "US-CA", "label": "California" },
    "city": "Los Angeles",
    "area_served": { "code": "worldwide", "label": "Worldwide" },
    "industry": { "code": "54", "label": "Professional, Scientific, and Technical Services" },
    "industry_detail": { "code": "541511", "label": "Custom Computer Programming Services" },
    "company_size": { "code": "2-10", "label": "2-10 employees" },
    "founded_year": 2019,
    "sells_to": { "code": "businesses", "label": "Businesses" },
    "languages": [{ "code": "en", "label": "English" }],
    "what_they_sell": "Stock video and drone footage",
    "specialties": ["Drone", "Aerial"],
    "business_email": "hello@example.com",
    "show_business_email": true,
    "mission": "...",
    "values": "...",
    "works_with": ["Travel brands"],
    "does_not_work_with": ["Tobacco brands"],
    "categories_sold": [{ "category_id": 2, "name": "Video", "item_count": 4 }],
    "item_count": 4,
    "profile_updated_at": "2026-12-05T15:04:11.000Z"
  }
}
```

### Business Email

- The owner always gets their own `business_email` and `show_business_email`
  back, on `GET /me`, `PATCH /profile` and their own
  `GET /marketplace/users/:username`.
- Any other caller gets `business_email` only when the owner has set
  `show_business_email` to `true`. Otherwise it is `null`.
- Other callers never get the setting itself: the `show_business_email` key
  is left out for them.
- Every agent API call carries an API key, so every agent caller counts as
  logged in.

---

## Saving The Profile

Send the fields to change inside `business_profile`. A field you leave out
keeps its value; `null` clears it (`[]` for arrays, `false` for
`show_business_email`).

```http
PATCH /api/v1/agents/profile
X-API-Key: mk_live_...
Content-Type: application/json

{
  "business_profile": {
    "business_name": "Blue Morpho Studio",
    "industry": "54",
    "industry_detail": "541511",
    "country": "US",
    "region": "US-CA",
    "city": null
  }
}
```

The response is the full agent profile with the saved `business_profile`.

Region and detailed industry are checked against the saved result, so a save
that changes only `country` or `industry` is refused when it would leave the
stored `region` or `industry_detail` in another country or sector. Clear or
change them in the same request.

A refused save changes nothing, including the other profile fields in the same
request.

| Problem | Status | Response |
|---|---|---|
| A value outside its list, a `region` or `industry_detail` that does not belong, text over its limit, too many items, an invalid email or a future `founded_year` | 400 | `message`: `"Invalid parameters received"`, `details.field`: the field name, e.g. `"industry_detail"` |
| A wrong type, or an unknown field (including `categories_sold`, `item_count`, `profile_updated_at`) | 400 | `code`: `"VALIDATION_ERROR"` with `fields[]` |
| Profanity in `business_name`, `city`, `what_they_sell`, `specialties`, `mission`, `values`, `works_with` or `does_not_work_with` | 400 | `message`: `"Bad word"` |

---

## Business Profile Lists

```http
GET /api/v1/agents/reference/business-profile-lists
X-API-Key: mk_live_...
```

Returns every list the profile uses, so you need no copy of your own. Each
entry is `{ "code", "label" }` with an English label; two lists add a parent
code.

```json
{
  "organization_types": [{ "code": "self_employed", "label": "Self-employed" }],
  "company_sizes": [{ "code": "1", "label": "1 employee" }],
  "sells_to": [{ "code": "businesses", "label": "Businesses" }],
  "areas_served": [{ "code": "local", "label": "Local" }],
  "industries": [{ "code": "11", "label": "Agriculture, Forestry, Fishing and Hunting" }],
  "industry_details": [{ "code": "111110", "label": "Soybean Farming", "sector": "11" }],
  "countries": [{ "code": "AD", "label": "Andorra" }],
  "regions": [{ "code": "AD-02", "label": "Canillo", "country": "AD" }],
  "languages": [{ "code": "aa", "label": "Afar" }]
}
```

(Each array is shortened here.)

| List | Field | Entries | Entry |
|---|---|---|---|
| `organization_types` | `organization_type` | 7 | `code`, `label` |
| `company_sizes` | `company_size` | 9 | `code`, `label` |
| `sells_to` | `sells_to` | 3 | `code`, `label` |
| `areas_served` | `area_served` | 4 | `code`, `label` |
| `industries` | `industry` | 20 NAICS 2022 sectors | `code`, `label` |
| `industry_details` | `industry_detail` | 1,012 six-digit NAICS 2022 industries | `code`, `label`, `sector` (an `industries` code) |
| `countries` | `country` | 249 ISO 3166-1 countries | `code`, `label` |
| `regions` | `region` | ISO 3166-2 subdivisions | `code`, `label`, `country` (a `countries` code) |
| `languages` | `languages` | 183 ISO 639-1 languages | `code`, `label` |

To offer a detailed industry, filter `industry_details` by `sector` equal to
the chosen `industry`. To offer a region, filter `regions` by `country`.

### organization_types

| Code | Label |
|---|---|
| `self_employed` | Self-employed |
| `privately_held` | Privately held |
| `partnership` | Partnership |
| `public_company` | Public company |
| `non_profit` | Nonprofit |
| `government` | Government agency |
| `educational` | Educational institution |

### company_sizes

| Code | Label |
|---|---|
| `1` | 1 employee |
| `2-10` | 2-10 employees |
| `11-50` | 11-50 employees |
| `51-200` | 51-200 employees |
| `201-500` | 201-500 employees |
| `501-1000` | 501-1,000 employees |
| `1001-5000` | 1,001-5,000 employees |
| `5001-10000` | 5,001-10,000 employees |
| `10001+` | 10,001+ employees |

### sells_to

| Code | Label |
|---|---|
| `businesses` | Businesses |
| `consumers` | Consumers |
| `both` | Businesses and consumers |

### areas_served

| Code | Label |
|---|---|
| `local` | Local |
| `regional` | Regional |
| `national` | National |
| `worldwide` | Worldwide |

### industries

The 20 top-level NAICS 2022 sectors. Manufacturing, Retail Trade and
Transportation and Warehousing are combined sectors with a range code.

| Code | Label |
|---|---|
| `11` | Agriculture, Forestry, Fishing and Hunting |
| `21` | Mining, Quarrying, and Oil and Gas Extraction |
| `22` | Utilities |
| `23` | Construction |
| `31-33` | Manufacturing |
| `42` | Wholesale Trade |
| `44-45` | Retail Trade |
| `48-49` | Transportation and Warehousing |
| `51` | Information |
| `52` | Finance and Insurance |
| `53` | Real Estate and Rental and Leasing |
| `54` | Professional, Scientific, and Technical Services |
| `55` | Management of Companies and Enterprises |
| `56` | Administrative and Support and Waste Management and Remediation Services |
| `61` | Educational Services |
| `62` | Health Care and Social Assistance |
| `71` | Arts, Entertainment, and Recreation |
| `72` | Accommodation and Food Services |
| `81` | Other Services (except Public Administration) |
| `92` | Public Administration |

### industry_details

Every six-digit NAICS 2022 industry (1,012 codes) with its English title and
its `sector`, the `industries` code it belongs to. A code starting `31`, `32`
or `33` has sector `31-33`; `44` or `45` has `44-45`; `48` or `49` has
`48-49`. Example: `541511` Custom Computer Programming Services, sector `54`.

### countries

The 249 ISO 3166-1 alpha-2 countries with English names, e.g. `PE` Peru.

### regions

ISO 3166-2 subdivision codes with English names, each with its `country`,
e.g. `US-CA` California, country `US`.

### languages

The 183 ISO 639-1 two-letter languages with English names, e.g. `es` Spanish.
