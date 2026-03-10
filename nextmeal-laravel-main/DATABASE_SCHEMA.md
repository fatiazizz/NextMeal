# NextMeal — Database Schematic Design

This document describes the database schema for the NextMeal Laravel application, derived from migrations and models.

---

## 1. Entity-Relationship Overview

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   users     │────<│  inventory   │>────│ ingredients │
└──────┬──────┘     └──────────────┘     └──────┬──────┘
       │                        │               │
       │               ┌────────┴────────┐      │
       │               │     units       │<─────┘ (base_unit, input_unit, etc.)
       │               └────────────────┘
       │
       ├────────────────< favorites >─────────────────┐
       │                                               │
       ├────────────────< shopping_list >──────┐      │
       │                                        │      │
       ├────────────────< notifications >──┐   │      │
       │                                   │   │      │
       ├── user_ingredient_thresholds ─────┼───┼──┐   │
       │                                   │   │  │   │
       └── user_suggestion_preferences ────┼───┼──┼───┼─── recipes
                                           │   │  │   │         │
┌─────────────┐  ┌──────────────────┐  ┌──┴───┴──┴───┴──┐  recipe_ingredients
│ categories  │  │ recipe_categories │  │ recipe_steps   │  recipe_steps
└──────┬──────┘  └────────┬─────────┘  └────────────────┘
       │                  │
       └────> ingredients │
                          └────────────> recipes <──── cuisines, cooking_methods
```

---

## 2. Table Definitions

### 2.1 Core / Reference Data

| Table | Purpose |
|-------|--------|
| **users** | App users (auth, roles, preferences) |
| **units** | Measurement units (mass, volume, count) and conversion factors |
| **categories** | Ingredient categories (e.g. Dairy, Vegetables) |
| **recipe_categories** | Recipe categories (e.g. Breakfast, Dessert) |
| **cuisines** | Cuisine types (e.g. Italian, Mexican) |
| **cooking_methods** | Cooking methods (e.g. Bake, Fry) |

### 2.2 Ingredients & Recipes

| Table | Purpose |
|-------|--------|
| **ingredients** | Global ingredient catalog (linked to category) |
| **ingredient_base_unit** | Default/base unit per ingredient |
| **ingredient_allowed_units** | Allowed units per ingredient (composite PK) |
| **ingredient_unit_conversions** | Conversion factors between units per ingredient |
| **recipes** | Recipe header (name, instructions, cuisine, category, method, owner) |
| **recipe_ingredients** | Recipe–ingredient many-to-many with quantity and unit |
| **recipe_steps** | Ordered steps per recipe |

### 2.3 User-Specific Data

| Table | Purpose |
|-------|--------|
| **inventory** | User’s stock of ingredients (quantity, unit, expiry, threshold) |
| **favorites** | User’s favorite recipes |
| **shopping_list** | User’s shopping list items |
| **user_ingredient_thresholds** | Low-stock thresholds per user/ingredient |
| **user_suggestion_preferences** | Suggestion preferences (snooze, source, status) |
| **notifications** | User notifications (expiry, low stock, etc.) |

### 2.4 Framework / System

| Table | Purpose |
|-------|--------|
| **sessions** | Laravel session store |
| **personal_access_tokens** | Laravel Sanctum API tokens |
| **cache** / **cache_locks** | Cache driver tables |
| **jobs** / **job_batches** / **failed_jobs** | Queue and failed jobs |

---

## 3. Detailed Table Schemas

### users
| Column | Type | Constraints |
|--------|------|-------------|
| user_id | char(36) | **PK** |
| name | string | |
| email | string | UNIQUE |
| password | string | (renamed from password_hash) |
| role | enum('system','admin','user') | DEFAULT 'user' |
| notifications_enabled | boolean | DEFAULT true |
| remember_token | string, nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### units
| Column | Type | Constraints |
|--------|------|-------------|
| unit_code | string(20) | **PK** (e.g. g, ml, tsp) |
| unit_kind | string(30) | (mass/volume/count) |
| base_unit | string(20) | |
| to_base_factor | decimal(12,6) | |

---

### categories
| Column | Type | Constraints |
|--------|------|-------------|
| category_id | char(36) | **PK** |
| name | string | UNIQUE |
| created_at | timestamp | useCurrent |

---

### recipe_categories
| Column | Type | Constraints |
|--------|------|-------------|
| recipe_category_id | char(36) | **PK** |
| name | string | UNIQUE |

---

### cuisines
| Column | Type | Constraints |
|--------|------|-------------|
| cuisine_id | char(36) | **PK** |
| name | string | UNIQUE |

---

### cooking_methods
| Column | Type | Constraints |
|--------|------|-------------|
| method_id | char(36) | **PK** |
| name | string | UNIQUE |

---

### ingredients
| Column | Type | Constraints |
|--------|------|-------------|
| ingredient_id | char(36) | **PK** |
| name | string | UNIQUE |
| category_id | char(36), nullable | **FK** → categories(category_id) ON DELETE SET NULL |
| image_url | string(500), nullable | |
| default_days_until_expiry | unsignedInteger, nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### ingredient_base_unit
| Column | Type | Constraints |
|--------|------|-------------|
| ingredient_id | char(36) | **PK**, **FK** → ingredients ON DELETE CASCADE |
| base_unit | string(20) | **FK** → units(unit_code) ON DELETE RESTRICT |

---

### ingredient_allowed_units
| Column | Type | Constraints |
|--------|------|-------------|
| ingredient_id | char(36) | **PK**, **FK** → ingredients ON DELETE CASCADE |
| unit_code | string(20) | **PK**, **FK** → units(unit_code) ON DELETE RESTRICT |

---

### ingredient_unit_conversions
| Column | Type | Constraints |
|--------|------|-------------|
| ingredient_id | char(36) | **PK**, **FK** → ingredients ON DELETE CASCADE |
| from_unit | string(20) | **PK**, **FK** → units(unit_code) ON DELETE RESTRICT |
| to_unit | string(20) | **PK**, **FK** → units(unit_code) ON DELETE RESTRICT |
| factor | decimal(12,6) | |
| is_approx | boolean | DEFAULT false |

---

### recipes
| Column | Type | Constraints |
|--------|------|-------------|
| recipe_id | char(36) | **PK** |
| owner_user_id | char(36), nullable | **FK** → users(user_id) ON DELETE SET NULL |
| recipe_name | string | |
| description | text, nullable | |
| instructions | text, nullable | |
| prep_time | string(50), nullable | |
| servings | integer | DEFAULT 1 |
| image_url | string(500), nullable | |
| cuisine_id | char(36), nullable | **FK** → cuisines ON DELETE SET NULL |
| recipe_category_id | char(36), nullable | **FK** → recipe_categories ON DELETE SET NULL |
| method_id | char(36), nullable | **FK** → cooking_methods ON DELETE SET NULL |
| created_at | timestamp | |
| updated_at | timestamp | |
| INDEX(owner_user_id) | | |

---

### recipe_ingredients
| Column | Type | Constraints |
|--------|------|-------------|
| recipe_ingredient_id | char(36) | **PK** |
| recipe_id | char(36) | **FK** → recipes ON DELETE CASCADE |
| ingredient_id | char(36) | **FK** → ingredients ON DELETE CASCADE |
| required_quantity | decimal(12,3) | |
| required_unit | string(20) | **FK** → units(unit_code) ON DELETE RESTRICT |
| created_at | timestamp | |
| updated_at | timestamp | |
| UNIQUE(recipe_id, ingredient_id) | | |

---

### recipe_steps
| Column | Type | Constraints |
|--------|------|-------------|
| recipe_step_id | char(36) | **PK** |
| recipe_id | char(36) | **FK** → recipes ON DELETE CASCADE |
| step_number | unsignedInteger | |
| description | text | |
| created_at | timestamp | |
| updated_at | timestamp | |
| INDEX(recipe_id) | | |

---

### inventory
| Column | Type | Constraints |
|--------|------|-------------|
| inventory_id | char(36) | **PK** |
| user_id | char(36) | **FK** → users ON DELETE CASCADE |
| ingredient_id | char(36) | **FK** → ingredients ON DELETE CASCADE |
| input_quantity | decimal(12,3) | |
| input_unit | string(20) | **FK** → units ON DELETE RESTRICT |
| base_quantity | decimal(12,3) | |
| base_unit | string(20) | **FK** → units ON DELETE RESTRICT |
| minimum_threshold | decimal(12,3), nullable | |
| image_url | string(500), nullable | |
| expiration_date | date, nullable | |
| last_updated | timestamp, nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |
| INDEX(user_id, ingredient_id) | | |
| INDEX(expiration_date) | | |

---

### favorites
| Column | Type | Constraints |
|--------|------|-------------|
| favorite_id | char(36) | **PK** |
| user_id | char(36) | **FK** → users ON DELETE CASCADE |
| recipe_id | char(36) | **FK** → recipes ON DELETE CASCADE |
| created_at | timestamp | |
| updated_at | timestamp | |
| UNIQUE(user_id, recipe_id) | | |

---

### shopping_list
| Column | Type | Constraints |
|--------|------|-------------|
| shopping_list_id | char(36) | **PK** |
| user_id | char(36) | **FK** → users ON DELETE CASCADE |
| ingredient_id | char(36), nullable | **FK** → ingredients ON DELETE SET NULL |
| quantity | decimal(12,3) | |
| unit_code | string(20) | **FK** → units ON DELETE RESTRICT |
| is_checked | boolean | DEFAULT false |
| created_at | timestamp | |
| updated_at | timestamp | |
| INDEX(user_id) | | |
| INDEX(user_id, is_checked) | | |

---

### user_ingredient_thresholds
| Column | Type | Constraints |
|--------|------|-------------|
| user_id | char(36) | **PK**, **FK** → users ON DELETE CASCADE |
| ingredient_id | char(36) | **PK**, **FK** → ingredients ON DELETE CASCADE |
| threshold_quantity | decimal(12,3) | |
| threshold_unit | string(20) | **FK** → units ON DELETE RESTRICT |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### user_suggestion_preferences
| Column | Type | Constraints |
|--------|------|-------------|
| preference_id | char(36) | **PK** |
| user_id | char(36) | **FK** → users ON DELETE CASCADE, INDEX |
| ingredient_id | char(36), nullable | **FK** → ingredients ON DELETE SET NULL |
| source_type | string(30) | (recipe/ingredient/system) |
| source_ref_recipe_id | char(36), nullable | **FK** → recipes ON DELETE SET NULL |
| status | string(20) | (active/snoozed/disabled) |
| snooze_until | timestamp, nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### notifications
| Column | Type | Constraints |
|--------|------|-------------|
| notification_id | char(36) | **PK** |
| user_id | char(36) | **FK** → users ON DELETE CASCADE |
| ingredient_id | char(36), nullable | **FK** → ingredients ON DELETE SET NULL |
| related_inventory_id | char(36), nullable | **FK** → inventory ON DELETE SET NULL |
| notification_type | string(30) | (expiration/low_stock/info) |
| severity | string(20) | (normal/safety) |
| state | string(20) | (active/resolved) |
| is_read | boolean | DEFAULT false |
| delivery_status | string(20), nullable | (sent/failed/skipped) |
| payload | json, nullable | |
| sent_at | timestamp, nullable | |
| created_at | timestamp | useCurrent |
| read_at | timestamp, nullable | |
| resolved_at | timestamp, nullable | |
| is_active | boolean | DEFAULT true |
| UNIQUE(user_id, related_inventory_id, notification_type, is_active) | | |
| INDEX(user_id, is_read) | | |

---

### sessions
| Column | Type | Constraints |
|--------|------|-------------|
| id | string | **PK** |
| user_id | char(36), nullable | **FK** → users ON DELETE CASCADE, INDEX |
| ip_address | string(45), nullable | |
| user_agent | text, nullable | |
| payload | longText | |
| last_activity | integer | INDEX |

---

### personal_access_tokens
| Column | Type | Constraints |
|--------|------|-------------|
| id | bigint | **PK**, auto-increment |
| tokenable_id | char(36) | INDEX(tokenable_id, tokenable_type) |
| tokenable_type | string | |
| name | text | |
| token | string(64) | UNIQUE |
| abilities | text, nullable | |
| last_used_at | timestamp, nullable | |
| expires_at | timestamp, nullable | INDEX |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### cache
| Column | Type | Constraints |
|--------|------|-------------|
| key | string | **PK** |
| value | mediumText | |
| expiration | integer | INDEX |

### cache_locks
| Column | Type | Constraints |
|--------|------|-------------|
| key | string | **PK** |
| owner | string | |
| expiration | integer | INDEX |

---

### jobs
| Column | Type | Constraints |
|--------|------|-------------|
| id | bigint | **PK** |
| queue | string | INDEX |
| payload | longText | |
| attempts | unsignedTinyInteger | |
| reserved_at | unsignedInteger, nullable | |
| available_at | unsignedInteger | |
| created_at | unsignedInteger | |

### job_batches
| Column | Type | Constraints |
|--------|------|-------------|
| id | string | **PK** |
| name | string | |
| total_jobs | integer | |
| pending_jobs | integer | |
| failed_jobs | integer | |
| failed_job_ids | longText | |
| options | mediumText, nullable | |
| cancelled_at | integer, nullable | |
| created_at | integer | |
| finished_at | integer, nullable | |

### failed_jobs
| Column | Type | Constraints |
|--------|------|-------------|
| id | bigint | **PK** |
| uuid | string | UNIQUE |
| connection | text | |
| queue | text | |
| payload | longText | |
| exception | longText | |
| failed_at | timestamp | useCurrent |

---

## 4. ER Diagram (Mermaid)

```mermaid
erDiagram
    users ||--o{ inventory : "has"
    users ||--o{ favorites : "has"
    users ||--o{ shopping_list : "has"
    users ||--o{ notifications : "receives"
    users ||--o{ user_ingredient_thresholds : "has"
    users ||--o{ user_suggestion_preferences : "has"
    users ||--o{ sessions : "has"
    users ||--o{ recipes : "owns"

    ingredients ||--o{ inventory : "in"
    ingredients ||--o{ recipe_ingredients : "in"
    ingredients ||--o{ ingredient_base_unit : "has"
    ingredients ||--o{ ingredient_allowed_units : "has"
    ingredients ||--o{ ingredient_unit_conversions : "has"
    ingredients ||--o{ user_ingredient_thresholds : "for"
    ingredients }o--|| categories : "belongs to"

    units ||--o{ inventory : "input_unit, base_unit"
    units ||--o{ recipe_ingredients : "required_unit"
    units ||--o{ ingredient_base_unit : "base_unit"
    units ||--o{ ingredient_allowed_units : "unit_code"
    units ||--o{ ingredient_unit_conversions : "from_unit, to_unit"
    units ||--o{ user_ingredient_thresholds : "threshold_unit"
    units ||--o{ shopping_list : "unit_code"

    recipes ||--o{ recipe_ingredients : "contains"
    recipes ||--o{ recipe_steps : "has"
    recipes ||--o{ favorites : "favorited"
    recipes }o--o| recipe_categories : "category"
    recipes }o--o| cuisines : "cuisine"
    recipes }o--o| cooking_methods : "method"
    recipes }o--o| users : "owner"

    inventory ||--o{ notifications : "related_inventory"

    users {
        char user_id PK
        string name
        string email UK
        string password
        enum role
        boolean notifications_enabled
    }

    ingredients {
        char ingredient_id PK
        string name UK
        char category_id FK
        string image_url
        int default_days_until_expiry
    }

    recipes {
        char recipe_id PK
        char owner_user_id FK
        string recipe_name
        text description
        text instructions
        string prep_time
        int servings
        string image_url
        char cuisine_id FK
        char recipe_category_id FK
        char method_id FK
    }

    inventory {
        char inventory_id PK
        char user_id FK
        char ingredient_id FK
        decimal input_quantity
        string input_unit FK
        decimal base_quantity
        string base_unit FK
        decimal minimum_threshold
        date expiration_date
    }

    units {
        string unit_code PK
        string unit_kind
        string base_unit
        decimal to_base_factor
    }

    categories {
        char category_id PK
        string name UK
    }

    recipe_categories {
        char recipe_category_id PK
        string name UK
    }

    cuisines {
        char cuisine_id PK
        string name UK
    }

    cooking_methods {
        char method_id PK
        string name UK
    }
```

---

## 5. Summary

- **Primary keys**: Most domain tables use `char(36)` UUIDs; `units` uses `unit_code`; framework tables use `id` or `key` where appropriate.
- **Foreign keys**: Relationships use CASCADE or SET NULL/RESTRICT as noted; `units` is RESTRICT to avoid breaking references.
- **Indexes**: Applied on foreign keys, common filters (e.g. `user_id`, `expiration_date`, `is_read`), and unique constraints (e.g. favorites, recipe_ingredients, notifications).
- **User data**: Users, inventory, favorites, shopping list, thresholds, suggestion preferences, and notifications are tied to `users`; recipes can have an optional `owner_user_id` for user-created recipes.

You can use this document as the single reference for the NextMeal database schematic design.
