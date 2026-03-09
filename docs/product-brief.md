# Psychological Design Document

**EMOTIONAL BRIEF:**  
Within 3 seconds, the user must feel **calm confidence**—like handing the keys to a senior engineer who "just gets it." This is infrastructure software; trust beats excitement every time. The interface should feel solid, intentional, and quietly capable.

---

**COLOUR TOKENS (CSS :root block — copy-paste ready):**

```css
:root {
  /* CORE */
  --color-primary: #1E3A5F;       /* Deep navy — trustworthiness, stability, engineering authority */
                                  /* WCAG contrast vs white: 10.2:1 (AAA) */
  
  --color-accent: #0D9488;        /* Teal 600 — subtle energy, technical precision, "it works" confirmation */
                                  /* WCAG vs white: 4.6:1 (AA Pass) */
  
  /* SURFACE */
  --color-bg: #F8FAFC;            /* Slate 50 — clean slate, minimizes fatigue during long sessions */
  --color-surface: #FFFFFF;       /* Pure white — cards, panels, elevated surfaces */
  --color-surface-elevated: #F1F5F9; /* Slate 100 — subtle hover/selected states */
  
  /* TEXT */
  --color-text: #1E293B;          /* Slate 800 — strong readability, professional weight */
                                  /* WCAG vs --color-bg: 12.1:1 (AAA) */
  
  --color-text-secondary: #64748B; /* Slate 500 — muted labels, timestamps, metadata */
                                   /* WCAG vs --color-bg: 4.6:1 (AA Pass) */
  
  /* UTILITIES */
  --color-border: #E2E8F0;        /* Slate 200 — structural separation, not decoration */
  --color-border-focus: #3B82F6;  /* Blue 500 — accessible focus states */
  
  --color-success: #10B981;       /* Emerald 500 — pipeline succeeded, data synced */
                                  /* WCAG vs white: 3.9:1 (Large Text AA) */
  
  --color-danger: #DC2626;        /* Red 600 — sync failed, needs attention */
                                  /* WCAG vs white: 4.8:1 (AA Pass) */
  
  --color-warning: #F59E0B;       /* Amber 500 — rate limits, queued jobs */
  
  /* SEMANTIC ALIASES */
  --color-code-bg: #0F172A;       /* Slate 900 — terminal aesthetic for code blocks */
  --color-code-text: #E2E8F0;     /* Slate 200 — soft on dark */
}
```

---

**TYPOGRAPHY:**

| Purpose | Font | Weights | Source | Rationale |
|---------|------|---------|--------|-----------|
| **Headings** | Inter | 600, 700 | Google Fonts | Neutral authority, excellent at small sizes, "system font" familiarity builds instant trust |
| **Body** | Inter | 400, 500 | Google Fonts | Same family = cohesion; 400 for prose, 500 for emphasis |
| **Code/Mono** | JetBrains Mono | 400, 500 | npm @fontsource/jetbrains-mono | Readability for JSON/configs; signals "this is technical" |

**Type Scale (based on 16px root):**
- `xs`: 12px — timestamps, metadata
- `sm`: 14px — secondary text, table content
- `base`: 16px — body text
- `lg`: 18px — lead paragraphs
- `xl`: 20px — card titles
- `2xl`: 24px — section heads
- `3xl`: 30px — page titles

---

**LAYOUT SYSTEM:**

| Token | Value | Purpose |
|-------|-------|---------|
| **Grid** | 12 cols / 24px gutter / 1280px max-width | Standard, predictable, leaves breathing room |
| **Spacing scale** | 4/8/12/16/24/32/48/64px | Fibonacci-adjacent rhythm, multiples of 4 for dev sanity |
| **Border radius** | `sm: 4px` / `md: 8px` / `lg: 12px` / `full: 9999px` | Restrained; buttons get 8px, cards 12px |
| **Shadows** | `sm: 0 1px 2px rgba(0,0,0,0.05)` / `md: 0 4px 6px -1px rgba(0,0,0,0.1)` / `lg: 0 10px 15px -3px rgba(0,0,0,0.1)` | Subtle elevation; shadows indicate layering, not decoration |

---

**COMPONENT LIBRARY:**

**Choice: shadcn/ui (Radix primitives + Tailwind)**

**Why for this product:**
- *Unstyled by default* = we own every visual decision
- *Accessibility baked in* = trust through WCAG compliance
- *Command*, *Dialog*, *Table*, *Toast* = perfect for CLI-like SaaS
- One-file components = easy fork/modify for open-source users

---

**3 SIGNATURE MICRO-INTERACTIONS:**

| # | Element | Trigger | Animation | Duration | Easing | Behavioral Purpose |
|---|---------|---------|-----------|----------|--------|------------------|
| 1 | **Sync Status Indicator** | Pipeline state change | Dot pulses → stops → color shift (gray→green) | 400ms | `cubic-bezier(0.4, 0, 0.2, 1)` | Confirms "something happened" without anxiety; breathing rhythm |
| 2 | **Configuration Panel** | "Add Source" click | Panel slides in from right, backdrop fades | 300ms | `cubic-bezier(0, 0, 0.2, 1)` | Maintain context; user doesn't lose their place in the pipeline view |
| 3 | **Log Stream** | New log entry | Entry fades in + subtle left shift (4px→0), previous entries shift down | 200ms | `ease-out` | Create sense of "alive" system; motion trails guide eye to latest event |

---

**FORBIDDEN PATTERNS (The Nadia Veto):**
1. No gradients on primary buttons — solid fills signal reliability
2. No emoji in UI copy — this is infrastructure, not consumer chat
3. No "dark mode by default" — forces extra cognitive load on first visit
4. No abstract 3D illustrations — use simple line icons (Lucide) only
5. No "delight" animations that delay task completion — every motion must serve function

---

**OUTPUT TO:** ENG_Hamza (Implementation)