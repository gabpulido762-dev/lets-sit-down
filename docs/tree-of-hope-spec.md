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
