# Design Brief

**Tone & Purpose**: Professional, approachable educational tool for teachers managing student rosters and generating balanced study groups. Information clarity over decoration.

**Differentiation**: Subject-colored merit badges. Groups visualized as distinct cards with subject-expert indicators. Balance metrics visible at a glance. No cognitive friction between student entry and group viewing.

**Color Palette**

| Token             | Light OKLCH         | Dark OKLCH          | Purpose                          |
|-------------------|-------------------|-------------------|----------------------------------|
| Primary (Teal)    | 0.54 0.2 192      | 0.7 0.18 192      | Navigation, group highlights     |
| Accent (Amber)    | 0.68 0.21 73      | 0.76 0.19 73      | CTAs, actionable states          |
| Success (Green)   | 0.65 0.18 130     | 0.72 0.16 130     | Strong subject performance       |
| Destructive (Red) | 0.58 0.2 24       | 0.68 0.18 22      | Low performance, removal states  |
| Neutral (Grey)    | 0.92 0 0          | 0.28 0 0          | Background, muted text           |

**Typography**

| Tier        | Font            | Usage                                 |
|-------------|-----------------|---------------------------------------|
| Display     | Plus Jakarta Sans | Page titles, group headers, emphasis |
| Body        | Nunito          | Form labels, student names, content   |
| Mono        | JetBrains Mono  | Student marks, data values            |

**Elevation & Depth**

- Header: `border-b` with subtle divider, `bg-card` + shadow-xs
- Student cards: `bg-card`, `border-border`, shadow-xs on hover
- Group cards: `bg-card`, `border-l-4 border-primary`, shadow-xs
- Popover/modals: `bg-popover`, `shadow-md`

**Structural Zones**

| Zone                | Treatment                                    |
|---------------------|----------------------------------------------|
| Header/Navigation   | `bg-card` with `border-b border-border`      |
| Sidebar (optional)  | `bg-sidebar` with `border-r border-sidebar-border` |
| Main Content        | `bg-background` with alternating `bg-muted/30` sections |
| Student Grid        | Cards in 1–3 column layout; subject badges inline |
| Group Cards         | `bg-card` with left accent border; member list below |
| Footer/Actions      | `bg-muted/40` with `border-t border-border`  |

**Spacing & Rhythm**

- Padding base: 0.5rem grid. Cards: 1rem–1.5rem internal padding.
- Section gaps: 2rem vertical, 1.5rem horizontal.
- Density: High. Compact student rows (32px height), visible mark columns.

**Component Patterns**

- Student cards: Name + 3 subject badges (green/amber/grey) + edit icon
- Group cards: Group label (e.g. "Group 1") + member avatars/names + balance score
- Subject badge: Small rounded pill with fixed color + text label + value
- Button hierarchy: Primary (teal), secondary (amber accent), tertiary (grey muted)

**Motion**

- Smooth: All interactive elements use cubic-bezier(0.4, 0, 0.2, 1) with 0.3s duration
- Group generation: Progress bar with fade-in
- Drag-and-drop: Cursor feedback + ghost element on drag start

**Constraints**

- No full-page gradients. No bounce animations. No card shadows > shadow-md.
- Radii: 0.5rem (lg/default), 0.375rem (md), 0.25rem (sm). No pills or full-radius elements.
- Ensure AA+ contrast on all text-on-background and text-on-primary combinations.

**Signature Detail**

Subject strength indicator: Inline badge system. Each subject shows "Subject Label: Score" in a fixed color (green for 80+, amber for 60–79, grey for <60). Teaches at a glance which student excels where.
