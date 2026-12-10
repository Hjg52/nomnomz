<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Application architecture
- Keep cooked totals on recipes and change them through a row-locked, caller-checked authenticated RPC; definer access intentionally lets Residents record cooking without granting edits to other authors' recipes, and revision checks prevent stale toast undo or corrections overwriting newer counts.
- Attach the current Supabase bearer through shared client function middleware so authenticated server actions validate the signed-in user.
- Keep the shared navigation in a reusable AppShell and give every main destination its own TanStack leaf route; this preserves consistent navigation and page metadata.
- Keep all household features genuinely empty on first use; never preload example recipes, ingredients, pantry stock, meal plans or shopping lists.
- Scope shared household data to `households` via `household_memberships` and `is_household_member` RLS helpers, using invite-code RPCs for household creation and joining so invite codes stay private.
- Put all visual roles and illustration colours in src/styles.css tokens so future themes keep the same structure.
- Keep modal sizing viewport-safe in the shared Dialog and use explicit responsive grid positions for recipe editor rows; this prevents clipped forms and displaced timer/remove controls on small screens.
- Configure status messages once in the root Toaster, reserve clearance above mobile navigation through its full breakpoint, and keep messages below modal overlays; this prevents messages from obstructing navigation or active dialogs.
- Keep recipe discovery in a separate import panel and convert public provider results into editable drafts; only Save writes household data, and the persisted source_url determines manual/imported provenance without rewriting existing recipes.
- Store household authority only in household_memberships, enforce it with authenticated RLS helpers and guarded membership RPCs, and mirror it with household-permissions controls; browser controls are not security boundaries.
- Keep invitation codes in a manager-readable household_invites table with a server-chosen membership role, and project only non-secret household columns; Guests and Residents must never retrieve invitation codes.
- Preserve recipe creator and household identity with a database trigger, and enforce child-row permissions through the parent recipe; editing ingredients must not bypass recipe ownership.
- SECURITY DEFINER membership and invitation RPCs are intentionally callable by authenticated users, validate the current caller before privileged changes, and pin search_path; role lookup needs definer access to avoid recursive membership RLS.
- Household creation/joining RPCs return non-secret JSON objects, never the households composite type; PostgREST expands composite responses into restricted invitation columns even when clients ignore the result.
- Load household choices through RLS and switch the active profile only to a membership-authorised household; surface failed account reads rather than presenting setup as if saved data disappeared.
- Keep email sending server-only through the managed email SDK and authenticated /lovable/email routes, with shared inline email styles; managed delivery avoids app queues and email tables, and inline styles work in inboxes.
- Bind membership helper user arguments to auth.uid() so direct calls cannot reveal other households; keep definer access to avoid recursive membership policies.
- Retrieve private recipe images through session-authenticated storage downloads, never signed bearer links; each new download rechecks membership and cannot be reused after removal.
- Apply the shared exact-host and recipe-path URL policy before every server import fetch and redirect; keep the fetch helper server-only and show rejection reasons in the import panel so arbitrary destinations cannot be contacted.
- Own the kitchen timer and per-recipe cooking-step positions in a root provider with a wall-clock deadline and gesture-unlocked reusable audio; preserve unfinished steps across navigation, reset completed recipes to step one, and keep its dock above mobile navigation and below toasts/modals.
- Persist unfinished new recipes, including image Files, in device IndexedDB under user-and-household keys; restore before editing, queue every change, and clear only on explicit discard or successful Save so drafts never publish incomplete household recipes.
- Consolidate similar and multi-recipe shopping list items in the view layer via canonical ingredient keys while keeping per-recipe rows intact in `shopping_list_items`; this preserves recipe provenance, safe unit separation and individual toggling without mutating saved data.
- Append individual recipe shopping additions through the existing RLS browser client, using fresh recipe ingredients, serving-scaled quantities and source notes; mark explicit additions as manual so weekly generation never removes them.
- Keep home-screen support manifest-only with local PNG icons derived from the exact brand font and palette; no app-shell service worker or offline caching is needed for installation.
- Keep planner sections in shared MEAL_TYPES and append one meal_plan_entries row per recipe, including snacks; independent rows preserve servings, editing and shopping totals without a per-slot limit.
- Render the startup splash in the document shell and signal readiness after initial account/page queries settle; dismiss once per document with a failure escape so navigation and background refreshes never block the app.
- Serve public shared recipes and their proxied photos (`/api/public/recipe-image/$recipeId`) strictly by validated UUID plus an explicit opt-in `is_shared` + `share_token` pair created via `enable_recipe_share`, projecting only non-private fields and verifying household-folder image prefixes without exposing storage paths, household IDs or table-wide anon policies.

- Keep mobile dock dimensions and clearance in shared CSS tokens so page content, timers and messages remain aligned.
- Compress photos in browser handlers before drafts/uploads; never rewrite saved photos.
