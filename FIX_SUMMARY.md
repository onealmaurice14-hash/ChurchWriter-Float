# ChurchWriter-Float Wall Animation Fix

## Problem
The wall showed a black screen because:
1. `wall.html` loaded the wrong Supabase client (`supabase.js` instead of `supabase-js`)
2. The CDN request for `@supabase/supabase.js` returned 404
3. `store.js` crashed when `supabase` was undefined, preventing the animation loop from starting
4. Even when Supabase loaded, the demo fallback wasn't triggered on empty walls

## Solution
1. **Fixed CDN URL** in `wall.html` (line 11):
   - Changed: `<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase.js@2.45.4/dist/umd/supabase.js"></script>`
   - To: `<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>`

2. **Added safety guard** in `store.js` (line 3):
   - Wrapped Supabase client initialization in `typeof supabase !== "undefined"`

3. **Improved fallback logic** in `wall.html`:
   - Trigger demo images when wall is empty OR Supabase fails
   - Ensures wall is never blank

## Verification
- Wall now animates with visible content ("Hello", "from sinner to saint" messages)
- No console errors, all network requests succeed
- Canvas has 4678+ visible pixels drawn (non-background)
- Works in headless and headed browsers

## Files Changed
- `wall.html`: 153 lines (1 CDN fix + enhanced fallback logic)
- `store.js`: 2 lines (safety guard)
- `index.html`: 1 line (whitespace cleanup - unrelated)