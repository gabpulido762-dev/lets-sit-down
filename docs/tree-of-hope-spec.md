# Let's Sit Down — Tree of Hope & Auth System
### Technical Spec for Implementation (hand this to Claude Code)

---

## 0. How to use this doc

This is written to be pasted into Claude Code as a build spec. Each section has a **data model**, **logic rules**, and **implementation notes**. Build in this order:

1. Auth (everything else depends on a `user_id`)
2. Tree of Hope data model + growth engine
3. Tree of Hope UI (render tree stages)
4. Rewards/meaningful-moments layer
5. Seasonal connection to Seasons of Hope

Don't build all four tree "modes" (single tree, multiple tree types, bouquet, seasonal skin) at once. **Recommendation: ship single tree + seasonal skin first.** Multiple tree species and bouquet-collection are v2 additions — the spec below flags which parts are MVP vs later.

---

## 1. Auth System

### 1.1 Stack recommendation

Since you're on Vercel already: **Supabase Auth** or **Clerk** will save you weeks vs. rolling your own. Both give you email/password + session management + password reset out of the box, and both have clean React SDKs.

- **Supabase** — better if you also want a Postgres DB for the Tree/journal data in the same place (kills two birds).
- **Clerk** — better if you want the fastest possible drop-in UI components.

Given you'll need a DB anyway for journal entries and tree state, **Supabase is the better fit** — one account, one dashboard, Postgres + Auth + Storage (for voice recordings/photos) together.

The rest of this section assumes Supabase. If you pick something else, the data model stays the same — just swap the auth calls.

### 1.2 Data model

```sql
-- Supabase's `auth.users` table handles core auth (email, password hash, sessions).
-- You extend it with a `profiles` table for app-specific data.

create table profiles (
  id uuid references auth.users(id) primary key,
  display_name text,
  created_at timestamptz default now(),
  last_active_at timestamptz default now(),
  timezone text default 'Asia/Manila'
);

-- Row Level Security — CRITICAL, do not skip
alter table profiles enable row level security;
create policy "Users can view own profile" on profiles
  for select using (auth.uid() = id);
create policy "Users can update own profile" on profiles
  for update using (auth.uid() = id);
```

### 1.3 Auth flow

1. **Sign up** — email + password (or magic link if you want zero-password friction). Create `profiles` row on signup via a Postgres trigger.
2. **Sign in** — standard email/password. Store session in `localStorage`/cookie via Supabase client SDK (handled automatically).
3. **Protected routes** — journal, tree, and seasonal pages require an active session. Redirect to `/login` if not authenticated.
4. **Guest mode (recommended)** — let people try journaling *before* forcing signup. Store entries in local state; prompt "Create an account to save your tree" after their first entry. This matters a lot for an app about emotional safety — a login wall on the homepage can feel cold before someone trusts the app.

### 1.4 Trigger for auto-creating profile

```sql
create function public.handle_new_user()
returns trigger as $$
begin
  insert into public.profiles (id, display_name)
  values (new.id, new.raw_user_meta_data->>'display_name');
  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();
```

---

## 2. The Tree of Hope — Data Model

### 2.1 Core principle (keep this pinned above the code)

> The tree is not a game mechanic. No penalties, no decay-based urgency, no "you're losing your streak" language anywhere in copy or logic. Growth only moves forward or holds still — it never reverses.

### 2.2 Tables

```sql
create table trees (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references profiles(id) not null,
  species text default 'default', -- MVP: only 'default'. v2: 'cherry_blossom', 'willow', etc.
  stage text default 'seed', -- seed | sapling | young_tree | blooming_tree
  water_points int default 0,      -- from writing
  sunlight_points int default 0,   -- from showing up
  leaves int default 0,            -- from reflection entries
  root_strength int default 0,     -- from voice journals
  flowers int default 0,           -- from self-kindness entries
  created_at timestamptz default now(),
  last_tended_at timestamptz default now(),
  is_active boolean default true   -- for multi-tree support later
);

create table tree_events (
  id uuid default gen_random_uuid() primary key,
  tree_id uuid references trees(id) not null,
  event_type text not null, -- 'water' | 'sunlight' | 'leaf' | 'root' | 'flower' | 'special_reward'
  reward_key text,          -- e.g. 'rainbow_leaf', 'moon_flower', null for ordinary events
  journal_entry_id uuid,    -- link back to the entry that caused this, nullable
  created_at timestamptz default now()
);

alter table trees enable row level security;
alter table tree_events enable row level security;
create policy "Users manage own trees" on trees for all using (auth.uid() = user_id);
create policy "Users manage own tree events" on tree_events for all
  using (tree_id in (select id from trees where user_id = auth.uid()));
```

### 2.3 Growth stage thresholds (tune these after real usage data)

| Stage | Trigger |
|---|---|
| 🌱 Seed | Default, 0 entries |
| 🌿 Sapling | 3 journal entries OR 5 total tending points |
| 🌳 Young Tree | 15 entries OR 30 tending points |
| 🌸 Blooming Tree | 40 entries OR 80 tending points, AND at least 5 flowers |
| 🦋 Full bloom (birds/butterflies appear) | Blooming Tree + 10 flowers + at least 1 special reward unlocked |

Use **OR** logic (entries vs. points) so people who write short daily notes and people who write occasional long reflective entries both progress reasonably.

### 2.4 Mapping journal actions → tree growth

| User action | Tree effect |
|---|---|
| Any journal entry submitted | +1 water |
| Entry submitted on a day with no entry in the last 3+ days ("showing up") | +1 sunlight |
| Entry tagged/detected as reflective (see 2.5) | +1 leaf |
| Voice journal entry | +1 root_strength |
| Entry contains self-compassionate language (see 2.5) | +1 flower |

Keep the increments simple integers — resist the urge to make this a complex scoring formula. The emotional read has to stay legible: "I wrote today, my tree grew a little."

### 2.5 Detecting entry "type" (reflection vs. self-kindness)

Two options, pick based on your appetite for AI cost:

- **Simple/free:** keyword or prompt-based. If the user answered a reflective prompt (vs. free write), tag it reflective. If your journal UI has a "how are you being kind to yourself today" prompt, any entry from that prompt = flower.
- **AI-assisted:** send entry text to a lightweight classification call (Claude Haiku) with a prompt like "does this entry show self-reflection / self-compassion? Answer only JSON: `{reflective: bool, self_kind: bool}`." Cheap, but adds a network call and a place where you're sending journal content to an external API — **flag this to the user explicitly in your privacy copy** if you do it, since journal content is sensitive.

Recommend starting simple/keyword or prompt-based for MVP. Add AI classification later if it's not accurate enough.

---

## 3. Tree Never Dies — Return Logic

```
On each login:
  days_since_last_tended = today - tree.last_tended_at

  if days_since_last_tended > 30:
    show_message("Welcome home. Your tree has been waiting for you.")
    # no point loss, no visual regression
  elif days_since_last_tended > 7:
    show_message("It's good to see you again.")
  else:
    no special message
```

Never subtract points or drop stage on return. The only thing that "quiets" over long absence, if you want a subtle visual cue, is *optional*: e.g. fewer ambient birds/butterflies rendering until the next entry — but the stage and point totals stay exactly where they were. This is cosmetic dimming, not decay — make sure it reads as "resting" not "wilting."

---

## 4. Meaningful Rewards

```sql
-- reward definitions — seed this as static config, not DB rows, since they're few and fixed
```

```ts
const REWARD_DEFINITIONS = {
  rainbow_leaf: {
    label: "Rainbow Leaf",
    condition: (ctx) => ctx.daysSinceLastEntry > 30,
    message: "A rainbow leaf appeared — for coming back."
  },
  moon_flower: {
    label: "Moon Flower",
    condition: (ctx) => ctx.entryHour >= 23 || ctx.entryHour < 4,
    message: "A moon flower bloomed — for the quiet late-night hours."
  },
  rain_lily: {
    label: "Rain Lily",
    condition: (ctx) => ctx.isFirstEntryAfterGap && ctx.gapDays > 14,
    message: "A rain lily grew — the first bloom after a hard season."
  },
  butterfly: {
    label: "Butterfly",
    condition: (ctx) => ctx.consecutiveReflectiveEntries >= 7,
    message: "A butterfly visited your tree."
  }
};
```

Check reward conditions **after** the normal point-award logic runs, once per journal submission. Award at most one new special reward per entry (avoid reward-spam undermining the "meaningful, not random" feel).

---

## 5. Seasonal Connection (ties into Seasons of Hope)

```ts
type Season = 'spring' | 'summer' | 'autumn' | 'winter';

const SEASON_SKIN = {
  spring: { treeAsset: 'tree_blossom.svg', ambientSound: 'birdsong.mp3' },
  summer: { treeAsset: 'tree_sunflower.svg', ambientSound: 'cicadas.mp3' },
  autumn: { treeAsset: 'tree_golden.svg', ambientSound: 'wind_leaves.mp3' },
  winter: { treeAsset: 'tree_snow_pine.svg', ambientSound: 'soft_snow.mp3' }
};
```

Season can be user-selected (matches whatever "Seasons of Hope" journal season they're in) rather than tied to real calendar date — that keeps it emotionally driven, not literal. Store `current_season` on the `trees` row or read it from wherever Seasons of Hope already tracks it.

---

## 6. MVP Cut Line

Ship this first, in this order:

1. ✅ Auth (Supabase email/password + guest mode)
2. ✅ Single tree, 4 growth stages, simple point system (Section 2.3–2.4, keyword-based type detection)
3. ✅ Never-dies return message (Section 3)
4. ✅ 2–3 rewards to start (moon_flower + rainbow_leaf are the easiest to implement, no NLP needed)
5. ✅ Seasonal skin tied to existing Seasons of Hope selector

**Defer to v2:** multiple tree species, bouquet collection, stylus/handwriting support, mixed-media entries, focus mode, collapsible sidebar. These are all good ideas but each is its own build — don't let scope creep delay getting the Tree of Hope live, since that's the emotional core you want people to attach to first.

---

## 7. Copy/tone guardrails for whoever writes UI strings

- Never use: streak, level up, XP, score, points (in front of the user — internally the DB field names are fine)
- Always frame growth as something that happened *because of* the user's care, not something the app granted them
- Absence copy is always welcoming, never guilt-inducing

---

## 8. Seasons of Hope → "The Book of Seasons"

### 8.1 Concept

Redesign the existing Seasons of Hope journal as a **physical-feeling book** — the user opens it, sees a cover, and flips through actual pages with a page-turn animation, rather than scrolling a normal web list. Each season (spring/summer/autumn/winter, per Section 5) is a chapter of the same book. This pairs with the paper-type system already planned (lined / dotted / grid / blank) — the paper style applies to the pages inside the book.

### 8.2 Data model

No new tables needed — reuse the existing journal entries table (or `tree_events`-adjacent journal table from Section 2). Add fields if not already present:

```sql
alter table journal_entries add column if not exists paper_style text default 'lined';
  -- 'lined' | 'dotted' | 'grid' | 'blank'
alter table journal_entries add column if not exists season text;
  -- 'spring' | 'summer' | 'autumn' | 'winter', ties to Section 5 seasonal skin
alter table journal_entries add column if not exists page_number int;
  -- position within that season's book, auto-incremented per user+season
```

### 8.3 Page-turn interaction (frontend)

Recommend a CSS 3D transform page flip rather than a heavy animation library — keeps it light:

- Each page is a `div` with `transform-style: preserve-3d`
- Flipping triggers a `rotateY()` transform with a subtle shadow gradient overlay for a paper-curl effect
- `react-pageflip` (React-specific, handles the 3D flip + drag gesture) is recommended over building from scratch given time constraints
- Keep flip duration short (400–600ms) so it doesn't slow someone down who wants to write quickly

### 8.4 Four separate books, one per season

Each season is its own standalone book the user can pick up, write in, and set back down — not one continuous scroll or one book with chapters. This matches how the user actually thinks about it: *"I'm in summer right now, let me pull up my summer book and write."*

- User has up to 4 books at once: Spring, Summer, Autumn, Winter — each its own object with its own cover, pages, and page count
- The user picks which season/book they're currently in (manually, or defaulted from the app's current season setting) and writes there
- A book is never "finished" or locked — when summer ends, the user doesn't close the book forever. They can pull up Autumn to start writing there, and come back to Summer any time (e.g. to reread, or if they want to add a late entry)
- Each book's cover visually reflects its season (ties into Section 5 seasonal skin: blossoms for spring, sunflowers for summer, golden leaves for autumn, snow pine for winter) so the shelf of books is recognizable at a glance
- A simple "bookshelf" or "choose your book" view lets the user select which season's book to open — this is the entry point before the page-flip reading/writing view

### 8.5 Data model addition for the bookshelf

```sql
-- one row per user per season - tracks page count / last opened, not the entries themselves
create table season_books (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references profiles(id) not null,
  season text not null, -- 'spring' | 'summer' | 'autumn' | 'winter'
  page_count int default 0,
  last_opened_at timestamptz default now(),
  created_at timestamptz default now(),
  unique(user_id, season)
);

alter table season_books enable row level security;
create policy "Users manage own season books" on season_books for all using (auth.uid() = user_id);
```

Each journal entry (Section 8.2) still links to a `season`, so pulling up "the Summer book" just means: fetch all journal entries where `user_id = current_user` and `season = 'summer'`, ordered by `page_number`.

### 8.6 Blank pages specifically

A blank page should still show a very faint page-number + date watermark in a corner (barely visible) so pages stay navigable. No lines, no grid, no dots — a genuinely blank writing surface for people who want to sketch, doodle, or write freely.

### 8.7 MVP note

This is a frontend/UX feature, not core to the emotional mechanic the way the Tree of Hope is. Sequence it after the Tree of Hope MVP — build order: Tree of Hope MVP → Book of Seasons redesign → remaining v2 items.

---

## 9. Ambiance Sounds

### 9.1 Concept

A small set of icons (~4–6 to start) representing background sounds — mix of nature (rain, wind, forest, ocean) and cozy/indoor (fireplace, cafe). Tapping an icon starts that sound looping quietly in the background; tapping it again (or tapping a different icon) stops it. Only one sound plays at a time — no mixing/layering for now.

### 9.2 Where it lives

Two access points, same underlying player:
- **Dedicated Ambiance page** — a simple grid of icons, tap to preview/select
- **Quick-access while journaling** — a small persistent control (e.g. a floating icon row or a collapsed player bar) visible on the writing page itself, so the user doesn't have to leave what they're writing to change the sound

### 9.3 Suggested starter sounds (pick 4–6)

| Icon | Sound |
|---|---|
| 🌧 Rain | Rain / light rain on window |
| 🔥 Fireplace | Crackling fire |
| 🌊 Ocean | Waves |
| 🌲 Forest | Wind through trees, birds |
| ☕ Cafe | Soft cafe ambience, distant chatter |
| 🎐 Wind | Gentle wind |

### 9.4 Implementation notes

- Use the HTML5 `<audio>` element with `loop` set to true, not a heavy audio library — this is simple background looping, not mixing/DJ functionality
- Only one `<audio>` instance active at a time: selecting a new sound stops and unloads the previous one before starting the new one
- Store the audio files in your hosting (Vercel serves static files fine) or a CDN — keep files compressed (aim under ~1–2MB each) so they load fast on first tap
- Persist the user's last-selected ambiance sound (and volume) in `localStorage` or a `profiles` field, so it's remembered next time they open the app — but always start **paused**, never auto-play on page load (auto-playing audio is jarring and many browsers block it anyway)
- Include a simple volume slider and a mute/stop control near wherever the current sound is shown
- Icons should show a clear "playing" state (e.g. a subtle pulse or highlight) so it's obvious which sound is currently active

### 9.5 Integration with the breathing exercise ("Take a Seat" page)

The same ambiance player (Section 9.1–9.4) is also available on the breathing exercise page — same 6 sounds, same player, no separate sound system. The user can pick a sound before or during the exercise; nothing auto-plays when the exercise starts (matches the "always start paused" rule in 9.4). This is just another quick-access point for the same underlying player, alongside the dedicated Ambiance page and the journaling quick-access control from 9.2.

### 9.6 MVP note

This is a nice-to-have polish feature, independent of the Tree of Hope and Book of Seasons work — it can be built in parallel or slotted in whenever convenient, since it doesn't depend on any other feature's data model.

---

## 10. Photo Upload (Scrapbook-style)

### 10.1 Concept

Users can attach real photos to a journal entry — multiple per entry — with captions, and position them freely on the page rather than having them locked in a fixed spot. This is what makes the "mixed journal entries / real scrapbook" idea from the original brainstorm actually work, not just look like it does.

### 10.2 Storage

Use **Supabase Storage** (same account as your auth/DB from Section 1 — no new service to set up):

```sql
-- Create a storage bucket (via Supabase dashboard or SQL)
-- Bucket name: 'journal-photos', set to private (not public)

-- RLS policy: users can only upload/view their own photos
create policy "Users upload own photos"
on storage.objects for insert
with check (bucket_id = 'journal-photos' and auth.uid()::text = (storage.foldername(name))[1]);

create policy "Users view own photos"
on storage.objects for select
using (bucket_id = 'journal-photos' and auth.uid()::text = (storage.foldername(name))[1]);
```

Store files under a path like `journal-photos/{user_id}/{entry_id}/{photo_id}.jpg` so the RLS policy above (which checks the first folder segment matches the logged-in user) works automatically.

### 10.3 Data model

```sql
create table entry_photos (
  id uuid default gen_random_uuid() primary key,
  entry_id uuid references journal_entries(id) not null,
  user_id uuid references profiles(id) not null,
  storage_path text not null,       -- path within the journal-photos bucket
  caption text,
  position_x float default 50,      -- percentage-based position on the page (0-100)
  position_y float default 50,
  rotation float default 0,         -- slight tilt for scrapbook feel, degrees
  width_percent float default 30,   -- photo size relative to page width
  created_at timestamptz default now()
);

alter table entry_photos enable row level security;
create policy "Users manage own entry photos" on entry_photos for all using (auth.uid() = user_id);
```

### 10.4 Upload flow

1. User taps an "add photo" button on the entry/page
2. Native file picker opens (or camera on mobile) — accept `image/*`
3. **Compress before upload** — resize/compress client-side (e.g. using the `browser-image-compression` npm package) to a reasonable max dimension (~1600px wide) before sending to Supabase Storage. This keeps storage costs and load times sane; scrapbook photos don't need to be full camera resolution.
4. Upload to Supabase Storage, get back the path, save an `entry_photos` row
5. Photo appears on the page as a draggable/resizable element

### 10.5 Scrapbook placement (frontend)

- Each photo renders as a positioned `div` (using `position_x`/`position_y` as percentages so it stays correctly placed across different screen sizes) with a small rotation for that "tossed-onto-the-page" feel
- Drag-to-reposition: on drag end, update `position_x`/`position_y` in the DB
- Pinch/drag-corner to resize: updates `width_percent`
- Tap a photo to add/edit its caption — render the caption as a small handwritten-style label near the photo, not a rigid form field, to keep the scrapbook feel
- Keep interactions simple (drag + resize + caption) — avoid building a full photo editor; this is about placement and personalization, not editing the image itself

### 10.6 MVP note

Ship a simpler version first if timeline is tight: **fixed single-column photo placement with captions**, no free-drag positioning. Add free positioning (10.5's drag/resize) as a fast-follow once the upload → storage → display pipeline is proven working. The upload/storage/RLS plumbing (10.2–10.4) is the part that has to be correct; the drag-and-drop polish can come after.

---

## 11. Stories Board — Composer & Reactions

### 11.1 Concept

The existing anonymous Stories feature gets two additions:
1. A **"write something" composer** at the top of the board (Facebook-style) — always visible, so posting a story feels as easy as posting a status update, not buried behind a separate "new story" flow
2. **Clickable reactions** on each story (same set as Facebook: Like, Love, Care, Haha, Wow, Sad, Angry) — counts are visible to everyone, but **who reacted stays anonymous**, matching the anonymous spirit of the whole Stories feature

### 11.2 Data model

```sql
-- Assumes an existing `stories` table; add if not present
create table if not exists stories (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references profiles(id) not null,  -- who posted (never shown publicly)
  content text not null,
  created_at timestamptz default now()
);

create table story_reactions (
  id uuid default gen_random_uuid() primary key,
  story_id uuid references stories(id) not null,
  user_id uuid references profiles(id) not null,
  reaction_type text not null, -- 'like' | 'love' | 'care' | 'haha' | 'wow' | 'sad' | 'angry'
  created_at timestamptz default now(),
  unique(story_id, user_id) -- one reaction per user per story; changing reaction updates this row
);

alter table stories enable row level security;
alter table story_reactions enable row level security;

-- Anyone logged in can read all stories (they're posted anonymously to the board)
create policy "Anyone can view stories" on stories for select using (true);
create policy "Users create own stories" on stories for insert with check (auth.uid() = user_id);

-- Reaction counts are public; but who reacted is never exposed via the API layer
create policy "Anyone can view reaction counts" on story_reactions for select using (true);
create policy "Users manage own reactions" on story_reactions for insert, update, delete using (auth.uid() = user_id);
```

**Important:** even though `story_reactions` rows technically contain `user_id`, the frontend must only ever query and display **aggregated counts** (`select reaction_type, count(*) from story_reactions where story_id = X group by reaction_type`) — never the raw list of who-reacted-what. Don't build any UI or endpoint that lists individual reactors, even for the story's own author. This is what keeps the "counted but anonymous" promise intact at the app level, not just the UI level.

### 11.3 Composer UI

- Fixed input box pinned at the top of the Stories board — placeholder text like *"Share something..."*
- Tapping it expands to a small text area + a "Post" button (matches the low-friction feel of a social feed composer)
- Since stories are anonymous, no name/avatar shown next to the composer or the posted story — just the board itself
- Posted stories appear at the top of the feed immediately (optimistic UI update) rather than waiting for a full page refresh

### 11.4 Reactions UI

- Each story shows a row of the 7 reaction icons below its content, each showing its current count
- Tapping a reaction toggles it on for that user (tap again to remove, tap a different one to switch — enforced by the `unique(story_id, user_id)` constraint, so a user can only have one active reaction per story at a time)
- The reaction the current user picked (if any) should be subtly highlighted for *them only* — that's the one piece of "who reacted" information that's fine to show, since it's just reflecting the user's own action back to them, not exposing anyone else's

### 11.5 MVP note

Ship with a smaller reaction set first if needed — e.g. just Like + Love + Care — and add the rest (Haha, Wow, Sad, Angry) once the core reaction/count pipeline (11.2) is proven working. The composer (11.3) and the anonymity guarantee (11.2's aggregation-only rule) are the two things that need to be right from the start.

---

## 12. Homepage Background

### 12.1 Logged-out (default) homepage

For anyone not signed in, the homepage uses a fixed default background: a warm sunset-over-grass photo, full-bleed behind the whole page (matches the reference design — left-aligned content, open sky/sunset on the right, soft translucent cards for the "I'm overwhelmed / I feel lost / I just need someone to talk to" entry points). This is a static, non-personalized image — same for every visitor until they sign in.

Keep the layout exactly as shown in the reference: logo top-left, nav top-center/right, "You Matter" pill button top-right, large script headline, short reassuring copy, then the three soft entry-point cards, left-aligned against the photo background with a soft overlay so text stays readable.

### 12.2 Logged-in homepage

Once a user signs in, the homepage background becomes **personalized** — tied to their `current_season` (same source used for the Tree of Hope's seasonal skin in Section 5 and the Book of Seasons cover in Section 8). So a user currently in "summer" sees a summer-toned homepage background; switching to "autumn" changes it accordingly. This reinforces the seasonal theme consistently across the whole app rather than just within the journal.

Reuse the same `SEASON_SKIN` mapping from Section 5 — extend it with a `homeBackground` field per season rather than creating a separate asset set:

```ts
const SEASON_SKIN = {
  spring: { treeAsset: 'tree_blossom.svg', ambientSound: 'birdsong.mp3', homeBackground: 'spring_bg.jpg' },
  summer: { treeAsset: 'tree_sunflower.svg', ambientSound: 'cicadas.mp3', homeBackground: 'summer_bg.jpg' },
  autumn: { treeAsset: 'tree_golden.svg', ambientSound: 'wind_leaves.mp3', homeBackground: 'autumn_bg.jpg' },
  winter: { treeAsset: 'tree_snow_pine.svg', ambientSound: 'soft_snow.mp3', homeBackground: 'winter_bg.jpg' }
};
```

### 12.3 MVP note

For MVP, it's fine to ship with just the default sunset background for both logged-out AND logged-in users, and add the seasonal personalization (12.2) as a fast-follow once `current_season` selection (from Section 5/8) is already working elsewhere in the app — no need to build the seasonal background switching before the seasonal data model itself exists.

---
