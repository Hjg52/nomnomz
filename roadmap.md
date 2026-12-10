# NomNomz roadmap

## Request efficiency — Version 1.15
- [x] Reuse unchanged recipe photos only after a successful household-authorised recipe read; preserve revocation and retry failed photos.
- [x] Remove redundant account reads and batch Planner and Shopping List reads without changing selection or freshness.
- [x] Prevent repeated same-account sign-in events from refreshing everything; clear private caches on identity changes.
- [x] All 213 tests pass, including nine request-count/privacy checks; Planner and Shopping List reads fall from two to one, account table reads from four to three, and unchanged photos require no repeat downloads. Build and signed-out browser navigation pass; Version 1.15 has a Performance note. Existing freshness is preserved pending the owner's optional caching-window choice. Signed-in phone browsing and actual push receipt remain unverified because the external Supabase session is unavailable.

## Advanced notification settings — Version 1.15
- [x] Persist independent timer, Shopping List, lunch and tea choices and enforce them during queueing and delivery.
- [x] Add an expandable advanced section and correct notification switch geometry.
- [x] All 204 tests pass; rollback-only checks verify every type, master opt-out and Shopping List queueing. Isolated browser checks at 402px and 1280px verify four choices and on/off switch geometry. Added Version 1.15 notes; actual phone receipt remains unverified.

## Kitchen push notifications — Version 1.15
- [x] Stop completed timers cancelling their due phone alert before scheduled delivery; retain pause, replacement and explicit cancel behaviour.
- [x] Add shopping-list alerts for other opted-in household members when items are added or removed, never ticks; group quick changes and recheck household membership before delivery.
- [x] Connect Firebase Cloud Messaging, add private device registration and the Profile notification toggle with iPhone/iPad Home Screen guidance.
- [x] Implement timer-finished alerts while NomNomz is closed and no more than two prewritten meal prompts each day at 12:30 and 17:30, with duplicate, stale-alert and unauthorised-caller protection.
- [x] Add Version 1.15 notes; all 185 app tests passed, with 16 final focused checks also passing after timer operation ordering was tightened. Protected callback returned 200 and Firebase credentials verified. Signed-in browser testing is unavailable for the user-managed Supabase account.
- [x] Owner added Firebase web-push fields and replaced the private dispatch secret; browser registration now loads only public configuration from the server, requesting permission directly from the toggle gesture.
- [x] All 190 tests and build checks pass; local dispatch rejects missing authorization and succeeds with the configured secret without delivery failures. Profile browser check encountered an existing account-loading hydration mismatch; signed-in phone registration and actual receipt remain unverified.
- [x] Verify the completion fix in an isolated browser and pass all 194 tests; rollback-only shopping checks pass for additions, removals, quiet ticks, grouping, opt-out and removed members. Published request logs confirm the external scheduler is successfully calling dispatch about once per minute.
- [ ] Publish the latest timer/delivery changes and verify a real phone notification; signed-in phone delivery cannot be exercised from this project session.

## Branded opening reveal — Version 1.15
- [x] Add the N. tile and NomNomz reveal, kitchen phrases on longer waits, a smooth exit and reduced-motion support without delaying ready pages.
- [x] Verify opening, readiness, failure escape and phone/desktop layouts; recorded in Version 1.15. All 16 relevant tests pass; browser checks at 320px, 402px and 1280px confirm phrase rotation, clean exit, no reopening on navigation and reduced-motion dismissal, with no browser errors.

## Recipe card opening — Version 1.15
- [x] Expand recipe links across their cards and keep favourite, shopping and sharing actions independent; restrict the lift-on-hover effect to mouse devices.
- [x] Record the fix in Version 1.15 dated 5 December; 23 relevant tests pass, and isolated cards at 402px and 1280px open from photo, title, description, metadata, footer and padding while all three actions stay separate. Live signed-in checks remain unavailable for the user-managed Supabase account.

## Paired mobile navigation
- [x] Reduce the mobile dock to Home, Recipes and Planner while preserving the desktop sidebar.
- [x] Pair Recipe book with Pantry, and Weekly plan with Shopping list, using mobile page switches; keep Profile in the kitchen menu.
- [x] Add the Version 1.1 note and verify navigation, active states, sliding highlight and phone/tablet/desktop layouts without changing household data. All 169 tests pass; real browser checks passed at 320px, 402px, 820px and 1280px.

## Automatic photo compression
- [x] Compress newly selected photos before draft saving and upload, keeping existing saved photos untouched.
- [x] Verify dimensions, format fallback, size savings and photo editing; add Performance improvements to Version 1.1 dated 3 December 2026. All 165 tests pass; real browser selection reduced a 14MB test image to 858KB and restored it from IndexedDB, with cover/reorder/delete checked. Signed-in upload/read-back is unavailable for the external Supabase account.

## Multiple recipe images & recipe size
- [x] Add ordered `image_paths` support on `recipes` (backfilling existing cover photos) without losing any existing recipes or photos.
- [x] Support uploading multiple photos per recipe, deleting photos, reordering them, and setting any photo as the cover image (with draft persistence).
- [x] Show a photo gallery on recipe detail pages and shared recipe links, plus a multi-photo badge on recipe cards.
- [x] Display a compact recipe storage size readout (recipe text + images) at the bottom of each recipe.
- [x] Update Version 1.1 change log and verify with tests and browser layout checks.

## Floating mobile glass menu
- [x] Replace the mobile menu with a floating frosted dock, preserve desktop and household data, and record it in Version 1.1.
- [x] Verify navigation and unobstructed page endings at 320px, 402px and 820px; desktop sidebar unchanged at 1280px, no browser errors, and 21 update-log/timer tests pass.

## Opening splash screen
- [x] Show the exact N. icon on its matching background during initial loading, without delaying a ready page or reopening on navigation.
- [x] Verify loading, dismissal and failure escape; all 142 tests pass, real signed-out phone/desktop opening checks pass with no browser errors, and Version 1.0 includes the note. Signed-in initial reads are covered by tests because external Supabase preview sessions are unavailable.

## Flexible meal planner
- [x] Keep adding recipes to any meal section without replacing earlier choices, including sides.
- [x] Add Snacks & extras to every day and the move menu, and record the changes in Version 1.0.
- [x] Test repeated additions, individual edits/removal and snack shopping-list inclusion; all 138 tests pass and isolated phone/desktop planner checks fit. Real signed-in saving/read-back is unavailable because the external Supabase project cannot provide a preview session.

## Individual recipe shopping
- [x] Add a Recipes-tab shopping action with servings choice and preserved existing list items; explicit additions survive weekly list generation.
- [x] Verify saving and failure handling through tests and phone/desktop dialog checks; all 132 tests pass. Real signed-in saving/read-back is unavailable because the external Supabase project cannot provide a preview session.

## Browser and home-screen icon
- [x] Create an N icon matching the main logo font, with browser and Apple/Android icon sizes.
- [x] Add manifest-only home-screen support without offline caching or changes to household data.

## Change log
- [x] Add an expandable change log at the bottom of Profile listing every update newest first, with the newest open by default and a note that more updates land here.
- [x] Write each day's notes as studio-style patch notes under New, Improved and Fixed headings, feature-level only.
- [x] Replace invented dates with actual daily groups for 2 and 3 December 2026, including today's icon and wording updates, without version numbers.

## Tactile micro-interactions — Phase 3
- [x] Add springy checkbox pop, pantry-sweep lift and smooth breakdown reveal on the Shopping List.
- [x] Add directional step-advance slide and soft-green prep check pulse in Cooking Mode.
- [x] Add upward cooked-count pill bump on recipe cards/detail and subtle active-press feedback across buttons and controls, honouring `prefers-reduced-motion`.

## Smart merged shopping list — Phase 2
- [x] Merge similar shopping list ingredients (such as butter and browned butter) and duplicate recipe ingredients (such as eggs from two recipes) non-destructively in the list view, keeping underlying rows and incompatible units intact.
- [x] Add a small faded expand toggle on merged items to inspect, tick or remove individual recipe or manual entries, with main-checkbox ticking updating all linked items together.
- [x] Record recipe source notes when generating a shopping list from the weekly meal plan while preserving exact pantry subtraction; verified with 110 passing tests and browser checks (live signed-in household data unavailable in the external Supabase preview).

## Home personalisation — Phase 1
- [x] Adapt the main Home greeting to Breakfast (5am–10am), Lunch (10am–3pm), Tea (3pm–10pm) and late-night bites, refreshing while the app remains open.
- [x] Make the main hero spotlight today’s planned meal with a cooking shortcut, or offer a time-appropriate planning or recipe-book action without duplicating the planned meal below.
- [x] Verify all four time states, phone/tablet layout and 101 app tests; live planned-meal rendering is covered by logic tests because signed-in household data is unavailable in the external Supabase preview session.

## Quality of life — Phase 2
- [x] Add time-aware Home meal suggestions (Breakfast 5am–10am, Lunch 10am–3pm, Tea 3pm–10pm, Late-night bite) with today's meal plan highlight and a Shuffle button.
- [x] Add tactile spring-pop favourite heart animations with optimistic updates on recipe cards and recipe detail pages.
- [x] Keep the screen awake automatically during Cooking Mode using the Screen Wake Lock API, with a manual toggle and automatic release on finish/exit.

## Quality of life — Phase 1
- [x] Move recipe Add ingredient and Add step buttons below their lists with auto-focus and Enter-to-add shortcuts.
- [x] Redirect to the Home screen after signing in or creating an account.
- [x] Replace split household onboarding forms with a single Set up your household modal (Create and Join tabs).
- [x] Add persistent household switcher and Add or join another kitchen controls in Profile and the top header.

## Cooked counts
- [x] Add household cooked counts, automatic completion logging, discreet log/undo controls and edit-total corrections.
- [x] Verify count corrections, permissions and zero floor with rollback-only database checks and 87 passing tests; isolated phone/tablet/desktop menus fit. Live signed-in cooking cannot be checked against this external Supabase project.

## Recipe drafts
- [x] Automatically preserve new recipe fields and photos on this device, restore after closing/reloading, and clear on successful saving or explicit discard.
- [x] Verify draft recovery, user/household isolation and failure handling without changing saved recipes; isolated mobile browser recovered text and photo after navigation/reload. Signed-in checks unavailable for the external Supabase project.

## Shared cooking timer
- [x] Reset cooking progress to step one after Finish cooking, keeping unfinished progress intact; all nine timer/cooking tests passed. Signed-in browser checks remain unavailable for external Supabase.
- [x] Add a floating-timer button that returns to the current cooking step without resetting the countdown; eight timer tests passed, and isolated real-link navigation and layout checked at phone/tablet/desktop sizes. Signed-in cooking checks remain unavailable for external Supabase.
- [x] Keep the cooking timer running and visible across pages, with pause/resume/cancel and return-to-recipe controls.
- [x] Add a gesture-enabled completion chime, mute control and supported-device vibration; six timer flow tests and isolated phone/tablet/desktop controls checked. Signed-in cooking checks unavailable for external Supabase; no saved data changed.

## Stage 1 — foundation
- [x] Central pastel design system, typography and mobile-first shell.
- [x] Main navigation and genuinely empty dashboard / section pages.
- [x] Connect external Supabase — connected to user's own Supabase project.
- [x] Authentication, profiles, household membership, secure joining and database security.

## Later stages requested in brief
- [x] Recipe CRUD, images, search, categories and favourites; non-AI JSON-LD URL import.
- [x] Monday-first weekly meal planner and adjustable servings.
- [x] Pantry inventory and expiry dates.
- [x] Shared shopping lists with safe quantity matching and pantry subtraction.
- [x] Cooking mode, checklist, timers and subtle milestone celebrations.

## Presentation tidy-up
- [x] Polish spacing, text wrapping and forms across screen sizes without changing saved data or persistence logic.
- [x] Verify seven available pages at four screen sizes and pass all 10 existing regression tests; signed-in recipe, planner, pantry and shopping checks remain unavailable for this external Supabase project.

## Recipe discovery
- [x] Separate manual Add recipe from Import recipe, with URL and TheMealDB search options.
- [x] Show Manual / Imported provenance on recipe book cards without changing existing data.
- [x] Test search, draft conversion and provenance; verify live browser search and signed-out phone/tablet screens. Signed-in saving and card checks are unavailable for the user-managed Supabase project.
- [x] Broaden multi-word searches, rank standard matches ahead of unrequested dietary variants, and distinguish related results from missing exact recipes; live searches find Chocolate Gateau and accurately identify banana alternatives rather than nonexistent banana bread.

## Household permissions
- [x] Enforce Head Chef / Cook / Resident / Guest rules, safe invitations and membership management without rewriting saved recipes.
- [x] Apply role-aware household and recipe controls and view-only Guest screens.
- [x] Test role helpers, management actions and rollback-only database permissions; verify phone/tablet screens and unchanged data counts. Live signed-in checks remain unavailable for external Supabase authentication.

## Household access repair
- [x] Restore Harry's active Harry & Megan household and remove only confirmed empty accidental households.
- [x] Repair creation/joining responses without exposing invitation codes; authenticated rollback-only creation/joining/RLS checks passed.
- [x] Add household switching and regression coverage. Existing recipes preserved; signed-in UI checks cannot run against this user-managed Supabase connection.

## Email setup
- [x] Prepare managed sending, branded account emails and secured email previews without changing household data.
- [ ] Activate sending after sender-domain DNS verification and publishing; external Supabase account-email activation must be confirmed in Emails settings.

## Selected security fixes
- [x] Bind household relationship checks to the signed-in user.
- [x] Replace one-hour recipe-photo links with membership-checked downloads.
- [x] Restrict URL imports and every redirect to approved recipe sites, with clear failure reasons and regression checks; signed-in end-to-end checks remain unavailable for external Supabase.
- [ ] Enable leaked-password protection; requires the external Supabase project's dashboard.
