# Project Progress Report — Opinion & Section 4.6 Recommendation

## Summary of What’s in the Report

Your report includes:
- **§1 Introduction** — NextMeal’s goal (ingredient-aware, expiry-based recommendations; reduce waste, manage inventory/shopping).
- **§2 Literature Survey** — Food waste and recipe recommendation (content-based vs constraint-based; NextMeal = constraint-based).
- **§3 Methodology** — Modular development; recommendation algorithm (match ratio mj/ms, expiration urgency uj, filtering/ranking).
- **§4 Design Details** — Architecture (Next.js/TS/Tailwind + Maria DB; backend incomplete, manual data); Users (normal vs admin); Data flow; System boundaries; UML (class + use case).
- **§4.6 Database Design** — **Currently empty** (only the heading).
- **§5–7** — Project plan (Gantt), questions/problems, future work.

---

## Opinion on the Report

**Strengths**
- Clear problem statement and positioning of NextMeal (constraint-based, expiry-aware).
- Literature and methodology are well aligned (modular approach, explicit formulas for match and urgency).
- Design section covers architecture, users, data flow, and boundaries in a structured way.
- Honest about current state (backend not complete, manual data, localhost) and about open issues (security, offline, notifications, scalability).

**What could be improved**
- **§4.6 is missing** — For a project that “has been completed” for frontend and database (as in §7), the database design should be documented. Filling 4.6 will make the report consistent and show that the DB is intentionally designed, not an afterthought.
- **§4.1** — You could add one sentence that the backend is (or will be) Laravel, so the stack is explicit (Next.js ↔ Laravel API ↔ Maria DB).
- **§4.2 Users** — The schema also has a `system` role (e.g. for automated tasks); you could mention “normal user, admin, and optionally system” if you use it.

Overall the report is coherent and suitable for a progress report; adding 4.6 will make it complete and stronger.

---

## Opinion on Section 4.6 (Database Design)

As it stands, **4.6 is only a heading with no content**. For a project that uses Maria DB and has the schema “refined” (as in §5), this section should explain:
- What the database is for (persisting users, ingredients, recipes, inventory, recommendations, etc.).
- How tables are grouped (reference data, domain data, user-specific data).
- Main design choices (e.g. UUIDs, foreign keys, units/conversions, indexes).
- How it supports the features you described (inventory, recommendations, shopping list, favorites, notifications).

Below is recommended text you can paste into **§4.6 Database Design** in your Word document.

---

## Recommended Text for Section 4.6 — Database Design

**Copy the following into your report under "4.6. Database Design".**

---

The database stores all persistent data required for user management, the ingredient and recipe catalog, inventory, recommendations, shopping list, favorites, and notifications. It is implemented in **Maria DB** and managed via **Laravel migrations** in the backend project.

**Table groups**

- **Core and reference data:** `users` (with roles: normal user, admin, and optionally system), `units` (measurement units and conversion factors), `categories` (ingredient categories), `recipe_categories`, `cuisines`, and `cooking_methods`. These tables provide stable lookup data used across the application.
- **Ingredients and recipes:** `ingredients` (global catalog linked to categories), `ingredient_base_unit`, `ingredient_allowed_units`, and `ingredient_unit_conversions` (to support different units and conversions per ingredient). Recipes are stored in `recipes` (with optional owner, cuisine, category, and cooking method), `recipe_ingredients` (quantities and units per recipe), and `recipe_steps` (ordered steps). This structure supports the recommendation algorithm, which compares required recipe quantities (in base units) with user inventory.
- **User-specific data:** `inventory` (each user’s stock: quantity, unit, expiration date, minimum threshold), `favorites`, `shopping_list`, `user_ingredient_thresholds`, `user_suggestion_preferences`, and `notifications` (e.g. expiry and low-stock). All are linked to `users`, so user data is isolated and secure.
- **Framework and system:** Laravel’s `sessions`, `personal_access_tokens` (API auth), and optional cache/queue tables.

**Design choices**

- **Primary keys:** Most domain tables use UUIDs (`char(36)`) for stable, non-sequential identifiers; `units` uses a short natural key (`unit_code`) such as g, ml, tsp.
- **Foreign keys and integrity:** Dependent data (e.g. a user’s inventory, favorites, recipe_ingredients) use `ON DELETE CASCADE` so that removing a user or recipe cleans up related rows. Optional references (e.g. recipe owner, notification’s related inventory) use `ON DELETE SET NULL`. The `units` table is referenced with `ON DELETE RESTRICT` to avoid breaking conversions and inventory.
- **Units and conversions:** Quantities are normalized using the `units` table and per-ingredient base units and conversions. Inventory stores both the user’s input quantity/unit and the normalized base quantity/unit so that the recommendation engine can compare recipe requirements with available stock and support the match score (ms) and expiration urgency (uj) described in §3.2.
- **Indexes and uniqueness:** Indexes are defined on foreign keys and on frequently used filters (e.g. `user_id`, `expiration_date` for inventory, `is_read` for notifications). Unique constraints prevent duplicate favorites per user/recipe and duplicate recipe–ingredient pairs per recipe.

**Relationship overview**

Users own inventory, favorites, shopping list, thresholds, suggestion preferences, and notifications. Recipes are linked to recipe categories, cuisines, and cooking methods; they reference ingredients through `recipe_ingredients` and have ordered `recipe_steps`. Inventory links users to ingredients and units; notifications can reference inventory items (e.g. for expiry or low-stock alerts). A full entity-relationship diagram and detailed table definitions are maintained in the project repository (e.g. in `DATABASE_SCHEMA.md`).

---

**End of recommended text for 4.6.**

You can shorten the “Relationship overview” paragraph if you have a separate ER diagram in the report; otherwise keeping it helps the reader see how the database supports the flows described in §4.3.
