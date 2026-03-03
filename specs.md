# War Track - Next.js Implementation Plan

## 1) Product Vision

War Track is an interactive timeline map of conflict events in the Middle East.
Users can move through time (hour/minute) and watch events play on a map:
- rockets
- drones
- aircraft
- bombardments
- other incident types

The app also includes a narrative/news-feed panel that updates as events occur.

## 2) Core User Experience

### Main screen layout
- Left: interactive map
- Bottom: timeline/progress scrubber with play/pause and speed controls
- Right: narrative feed of events (most recent first)

### Time travel behavior
- User sets current playback time with scrubber
- Events active at this time are animated on the map
- Feed highlights or pins major events at current time
- Optional "Live mode" jumps to current real time

### Feed and map interaction requirements
- Feed events are connected 1:1 with map events by `eventId`
- Feed list is ordered by event `startTime` (latest first in normal view)
- Feed section is scrollable with fixed height in desktop layout
- New incoming events appear at the top of the feed
- Hovering a feed item highlights the corresponding object/path on the map
- Clicking a feed item:
  - if event `startTime` is before current timeline time, move timeline back to event start
  - otherwise move timeline forward to event start
  - center map on the event and open event details

### Event animation logic
- Every event has start time and either:
  - end time, or
  - duration (minutes) to derive end time
- Moving events interpolate from start coordinate to end coordinate while active
- Point events (e.g., strike at one location) pulse/flash at location

## 3) Tech Stack

- Framework: Next.js (App Router, TypeScript)
- UI: shadcn/ui + Tailwind CSS
- Database: PostgreSQL
- ORM: Prisma
- Local DB: Docker Compose
- Validation: Zod
- Maps:
  - Option A: MapLibre GL JS (recommended, open ecosystem)
  - Option B: Mapbox GL (if you want Mapbox styles/features)

## 4) Project Structure (Recommended)

```txt
app/
  (public)/
    page.tsx                   # main map + timeline + feed
  admin/
    events/page.tsx            # manage events
    narratives/page.tsx
  api/
    events/route.ts            # GET, POST
    events/[id]/route.ts       # PATCH, DELETE
    narratives/route.ts
    playback/route.ts          # query events for time range
components/
  map/
    war-map.tsx
    moving-object-layer.tsx
  timeline/
    playback-controls.tsx
    time-slider.tsx
  feed/
    narrative-feed.tsx
lib/
  db.ts
  time.ts
  geo.ts
  validation/
    event.ts
    narrative.ts
prisma/
  schema.prisma
  seed.ts
docker-compose.yml
```

## 5) Data Model (Prisma + PostgreSQL)

### Primary entities

1. Event
- `id` (uuid)
- `title`
- `description`
- `type` (ROCKET, DRONE, AIRCRAFT, BOMBARDMENT, NAVAL, OTHER)
- `objectType` (e.g., "shahed-136")
- `startTime` (timestamptz)
- `endTime` (timestamptz, nullable if duration used initially)
- `durationMinutes` (int, optional)
- `startLat`, `startLng`
- `endLat`, `endLng` (nullable for static events)
- `sourceCountry`, `targetCountry` (optional)
- `importance` (1-5)
- `status` (CONFIRMED, DISPUTED, REJECTED)
- `createdAt`, `updatedAt`

2. Narrative
- `id` (uuid)
- `headline`
- `body`
- `eventId` (nullable relation for global narrative entries)
- `publishedAt` (timestamptz)
- `sourceLabel` / `sourceUrl`
- `createdAt`

3. AssetType (optional)
- Defines icon/animation metadata for each object type
- Example: drone icon, rocket trail color, speed multiplier hints

4. ObjectVisual (recommended)
- Lets you define the map shape/icon for each event object via SVG
- Fields:
  - `id` (uuid)
  - `key` (unique, e.g., `shahed_drone`, `f35_jet`, `bombing_blast`)
  - `label`
  - `kind` (`INLINE_SVG`, `SVG_URL`, `SYMBOL`)
  - `svgContent` (nullable text, sanitized)
  - `svgUrl` (nullable, for hosted asset)
  - `viewBox` (e.g., `0 0 24 24`)
  - `defaultWidth`, `defaultHeight`
  - `rotationMode` (`NONE`, `HEADING`)
  - `anchorX`, `anchorY` (0-1 normalized anchor point)
  - `themeColor` (optional default color)
  - `createdAt`, `updatedAt`

5. Landmark
- Represents fixed map entities (airport, radar, base, port, city marker)
- Fields:
  - `id` (uuid)
  - `name`
  - `type` (`RADAR`, `AIRPORT`, `AIRBASE`, `PORT`, `CITY`, `OTHER`)
  - `lat`, `lng`
  - `country` (optional)
  - `isActive` (boolean)
  - `importance` (1-5)
  - `landmarkVisualKey` (maps to visual asset key)
  - `description` (optional)
  - `createdAt`, `updatedAt`

6. VisualAsset (shared registry for event objects + landmarks)
- Unified catalog for SVG assets from Figma or uploaded files
- Fields:
  - `id` (uuid)
  - `key` (unique, e.g., `radar_system`, `airport_terminal`, `shahed_drone`)
  - `category` (`EVENT_OBJECT`, `LANDMARK`, `GENERIC`)
  - `sourceType` (`INLINE_SVG`, `OBJECT_STORAGE_URL`)
  - `svgContent` (nullable, sanitized)
  - `assetUrl` (nullable; S3/R2/Supabase storage URL)
  - `sourceTool` (`FIGMA_EXPORT`, `MANUAL_UPLOAD`, `INTERNAL_DESIGN`)
  - `version` (int)
  - `viewBox`, `defaultWidth`, `defaultHeight`
  - `createdAt`, `updatedAt`

### Indexing strategy
- Index `Event.startTime`, `Event.endTime`
- Composite index `(startTime, endTime)`
- Index `Narrative.publishedAt`
- Unique index on `ObjectVisual.key`
- Index `Landmark.type`, `Landmark.isActive`
- Unique index on `VisualAsset.key`
- Optional PostGIS later if moving to advanced geospatial queries

## 6) API Design (Next.js Route Handlers)

### Public APIs
- `GET /api/playback?from=...&to=...`
  - returns events/narratives in time window
- `GET /api/events?start=...&end=...&type=...`
- `GET /api/narratives?cursor=...`
- `GET /api/landmarks?type=...&active=true`
- `GET /api/visual-assets?category=LANDMARK`

### Admin APIs
- `POST /api/events`
- `PATCH /api/events/:id`
- `DELETE /api/events/:id`
- `POST /api/narratives`
- `POST /api/landmarks`
- `PATCH /api/landmarks/:id`
- `DELETE /api/landmarks/:id`
- `POST /api/visual-assets`
- `PATCH /api/visual-assets/:id`

### Validation rules
- If `endTime` missing and `durationMinutes` exists, compute `endTime`
- `startTime` must be <= `endTime`
- Coordinates must be valid lat/lng bounds
- Static events require at least start coordinate
- Event `objectType` must map to existing `ObjectVisual.key` (or fallback icon)
- Inline SVG must be sanitized (strip script/event attributes)
- `Landmark.landmarkVisualKey` must map to `VisualAsset.key` with category `LANDMARK`
- Landmark coordinates must be valid and required

## 7) Playback Engine Design

Create a client-side playback store (Zustand or React state machine):
- `currentTime`
- `isPlaying`
- `speed` (0.5x, 1x, 2x, 5x, 10x)
- `windowStart/windowEnd` for prefetching
- `hoveredEventId` for feed-map highlight sync
- `selectedEventId` for click-to-focus behavior

Algorithm per animation frame:
1. Advance `currentTime` based on speed
2. Filter active events where `startTime <= currentTime <= endTime`
3. For moving events, compute progress:
   - `t = (currentTime - startTime) / (endTime - startTime)`
   - position = linear interpolation between start/end coordinates
4. Render markers/paths
5. Update narrative panel ordering by `publishedAt` or event time

Interaction handlers:
- `onFeedHover(eventId)` -> set `hoveredEventId`; map layer renders thicker stroke/glow for matching event
- `onFeedLeave()` -> clear `hoveredEventId`
- `onFeedClick(event)` -> set `currentTime = event.startTime`, set `selectedEventId`, animate map to event geometry

Object icon rendering:
- Resolve icon by event `objectType` -> `ObjectVisual`
- If `rotationMode=HEADING`, rotate icon using bearing from start->end
- Support scale by zoom and optional status ring (CONFIRMED/DISPUTED)
- Fallback order:
  1) object visual by key
  2) event type default icon
  3) generic marker

Landmark rendering:
- Render landmarks as persistent layer independent of playback time
- Optionally toggle by type (Radar, Airport, etc.)
- On hover/click, show popover with landmark details
- Use decluttering rules at low zoom (cluster or hide less important landmarks)

## 8) UI Components with shadcn

- `Card` for event/narrative entries
- `Tabs` for feed filters (All, Drones, Rockets, Air)
- `Slider` for timeline scrubber
- `Popover` / `Dialog` for event detail
- `Badge` for status and event type
- `Sheet` for mobile narrative panel

Design notes:
- Dark map theme, high-contrast markers
- Color by event type (consistent legend)
- Accessible keyboard controls for timeline and playback
- Feed panel uses `ScrollArea` so long timelines remain usable
- Selected feed event has active style, hovered event has hover style
- Keep SVG silhouettes simple for readability at small sizes
- Use separate visual families: drones, jets, missiles, blast markers
- Use dedicated landmark visual language (radar dishes, runways, port cranes)

## 8.1) Event Object Shape System (SVG)

Goal: You can define exactly how each object appears on the map (Shahed drone, bombing, F-35, etc.).

Implementation approach:
- In admin panel, add "Object Visuals" management page
- Admin can:
  - create visual key
  - paste inline SVG or upload SVG file URL
  - preview icon at multiple sizes (16, 24, 32, 48)
  - set rotation mode and anchor point
- Event form references visual key through `objectType`

Rendering strategy:
- Preload SVG symbols once, then reuse for markers/layers
- For moving objects, rotate icon to movement heading
- For bombing events, use animated pulse/ring plus blast SVG

Security and quality constraints:
- Sanitize SVG before storing/rendering
- Limit SVG size (e.g., max 25KB) to keep map performance stable
- Disallow external scripts, foreignObject, and event handlers
- Version visuals so changing an icon does not break historical playback unexpectedly

Starter visual keys:
- `shahed_drone`
- `f35_jet`
- `rocket_projectile`
- `bombing_blast`
- `air_defense_intercept`

## 8.2) Landmark System

Goal: Show fixed strategic landmarks on the map (radar sites, airports, etc.) with custom SVG icons.

Functional behavior:
- Landmarks always render on map unless user disables them via layer toggles
- Landmark filters: `All`, `Radar`, `Airports`, `Ports`, `Other`
- Landmark click opens side panel/details card and can center map
- Landmark style supports active/inactive visual state

Admin workflow:
- Create/edit landmarks with name, type, coordinates, description
- Select visual key from `VisualAsset` catalog
- Bulk import landmarks via CSV/JSON for initial setup

## 9) Visual Asset Storage (Figma SVG -> Production)

Recommended default: **Cloudflare R2 (S3-compatible)** for low-cost object storage and simple CDN delivery.
Alternatives:
- AWS S3 + CloudFront (most standard enterprise option)
- Supabase Storage (good if already using Supabase ecosystem)

Proposed pipeline:
1. Designer exports SVG from Figma
2. Admin uploads SVG in app (or pastes SVG text)
3. Backend sanitizes SVG
4. Store sanitized file in object storage bucket:
   - `visual-assets/landmarks/...`
   - `visual-assets/event-objects/...`
5. Save metadata + URL in `VisualAsset`
6. Map loads icons from cached URL and registers them once

Storage rules:
- Bucket should be private-write, public-read via signed-safe URL/CDN
- Enforce file type `image/svg+xml`
- Enforce size limits (e.g., 25KB default, 50KB hard max)
- Use versioned file naming to avoid cache collisions:
  - `radar_system/v3.svg`

Why object storage over DB-only SVG:
- Better caching/CDN performance for map rendering
- Easier asset lifecycle/versioning
- Lower DB payload and faster API responses

## 9) Local Development Setup (Docker + Prisma)

### docker-compose.yml
- `postgres` service
- volume for persistent local data
- exposed port `5432`

### env
- `DATABASE_URL=postgresql://postgres:postgres@localhost:5432/wartrack`

### bootstrap commands
1. `npx create-next-app@latest war-track --typescript --tailwind --app`
2. `npm install prisma @prisma/client zod`
3. `npm install @prisma/adapter-pg pg`
4. `npx shadcn@latest init`
5. `docker compose up -d`
6. `npx prisma init --datasource-provider postgresql`
7. Define schema + run `npx prisma migrate dev --name init`
8. `npx prisma db seed`
9. `npm run dev`

## 10) Suggested Delivery Phases

### Phase 1 - Foundations (Day 1-2)
- Next.js app scaffold
- Docker Postgres + Prisma wired
- Initial schema and migrations
- Seed sample events/narratives

### Phase 2 - Read Experience (Day 3-5)
- Map rendering
- Timeline scrubber and playback controls
- Event interpolation animations
- Narrative feed synced with time

### Phase 3 - Admin CRUD (Day 6-7)
- Admin pages for events/narratives
- Form validation and status workflow
- Protected admin routes

### Phase 4 - Quality + Performance (Day 8-9)
- Time-window API optimization
- Caching strategy for playback queries
- Loading states, empty states, error handling
- Basic tests (API + utility math)

### Phase 5 - Deploy (Day 10)
- Deploy Next.js app (Vercel)
- Managed Postgres (Neon/Supabase/RDS)
- Run production migrations
- Add monitoring/logging

## 11) Extra Features (Recommended)

- Event confidence score + source citations
- "Fog of war" mode (show uncertainty visually)
- Heatmap overlay by time range
- Compare two timestamps side-by-side
- Export timeline snapshot/shareable link
- Incident clustering at low zoom
- Alert subscriptions (email/telegram/web push)

## 12) Risks and Mitigations

- Data accuracy risk -> Add source links, status labels, confidence score
- Performance risk with many events -> Time-window queries, clustering, lazy render
- Sensitive content risk -> Content policy/moderation in narratives
- Timezone confusion -> Store in UTC, render in user timezone with clear label

## 13) Definition of Done (MVP)

MVP is complete when:
- User can scrub time and watch active events animate on map
- Narrative feed updates according to selected time
- Admin can create/update/delete events
- Data persists in PostgreSQL through Prisma
- App runs locally with Docker and deploys successfully
