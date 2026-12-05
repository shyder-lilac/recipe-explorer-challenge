# Savora - Personalized Recipe Explorer

A recipe app that runs from one HTML file. It works offline, needs no build step, and has no accounts.

## Run it

Open `index.html` in any modern browser (double-click works). Everything is stored in `localStorage`.

## What it does

- **35 curated recipes** across 12 cuisines, each with ingredients, steps, nutrition estimates, diets and allergens.
- **Settings** - open it from the header to choose a light, dark or system theme, toggle live recipes, and keep the screen awake.
- **Screen awake** - on by default, Savora asks the browser to keep phones and tablets from dimming or locking while the page is visible. It re-acquires after tab switches; turning it off restores normal sleep behavior.
- **Taste profile** - open it from the header to set favourite cuisines, diet, allergens, max cook time, skill level, and five flavour sliders. Allergies and diets are hard filters; the rest shapes ranking. Low sodium is estimated for the built-in recipes.
- **Ratings** - rate any recipe 1-5 stars. Ratings feed an affinity model that re-ranks cuisines and diet tags, so the "For you" feed improves as you use it.
- **Pantry mode** - type what you have; recipes are ranked by match percentage, with the missing ingredients listed. Salt, pepper, oil and water are assumed.
- **Shopping list** - add every ingredient from a recipe in one click. Duplicates merge (quantities and source recipes shown), items can be checked off, and the list copies to the clipboard or exports as `.txt` / `.csv`.
- **Cook mode** - a full-screen, one-step-at-a-time view with a progress bar, keyboard navigation, an ingredient checklist, and a one-tap countdown timer whenever a step mentions minutes. Cook mode always requests the screen wake lock.
- **Weekly picks** - three deterministic picks per week (seeded by the ISO week), biased toward your profile and favorites.
- **Favorites** - heart any recipe; favorites get a ranking boost.
- **Live recipes** - on by default, importing from [TheMealDB](https://www.themealdb.com). Search with the header box to pull matching meals, or keep scrolling to load more. New imports stack below what is already on screen, so the list never jumps. Diet, time, type and allergen tags for live imports are estimated automatically.
- **Type filter** - narrow the Explore feed to breakfast, appetizers, entrees or desserts.

## Tips

- Press `/` to jump to search.
- `Esc` closes the recipe detail or cook mode.
- In cook mode, `←` and `→` move between steps.
- The "Surprise me" button picks a random recipe from the current filters.
- Shopping exports include unchecked items only, so check things off as you buy them.
- Live imports need internet; everything else works offline.

## Notes

- Nutrition values are estimates, not lab data.
- Low sodium is a rough estimate based on the ingredient list and assumes about 600 mg per serving as the cutoff. It covers the built-in recipes only; live imports are excluded because their ingredient data is too inconsistent. Check labels and season to taste if you are limiting sodium for medical reasons.
- Allergen inference for live imports is heuristic - always check labels if you have a serious allergy.
- Data lives in `localStorage`. The OpenCode preview opens files on an isolated per-tab origin, so a hard reload there can reset it; opening `index.html` in a regular browser persists normally.
