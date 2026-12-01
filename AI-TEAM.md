# AI team brief: Plico - Family Recipe Box

Three AI tools work on this repo. Claude leads and makes every change; Gemini reviews; a local model (Qwen 3.5 9B) drafts bulk content. Helpers receive this file as context.

## What this project is
Plico, an open-source (MIT), self-hosted family recipe box on Supabase, including a meal planner with budget, shopping list, pantry inventory with barcode scanning, and grocery prices.

## Roles
- **Local model**: normalizes ingredient names, units and tags across recipes, and proposes grocery product matches, in batches.
- **Claude**: reviews those proposals, writes approved changes, builds features.
- **Gemini**: reviews data-model, schema and migration changes before release, since self-hosted installs pick them up.

## What a Gemini review checks
- Migrations are safe for existing installs (no data loss, reversible where possible).
- Row-level security and account sharing rules are correct.
- Units and quantity scaling are consistent (servings and ingredient-size scaling).
- Setup docs match the code.

## Rules
- Reviews list findings; they never edit the repo.
- Ingredient changes the local model is unsure of go to a person, not straight into the database.
- Personal recipe data is never committed to this repo.
