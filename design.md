# AquaTrace Main Page — UI/UX Design System & Architectural Specification

> **Target File:** `frontend/index.html`  
> **Design Paradigm:** Neo-Brutalist Maritime Tactical & Editorial Telemetry  
> **Audience:** Maritime Intelligence Analysts, Coast Guard Investigators, Environmental Scientists, Maritime Law Enforcement  
> **Document Status:** Comprehensive UI/UX Design Blueprint

---

## 📑 Table of Contents
1. [Design Philosophy & Aesthetic Direction](#1-design-philosophy--aesthetic-direction)
2. [Color Palette & Token System](#2-color-palette--token-system)
3. [Typography Hierarchy](#3-typography-hierarchy)
4. [Spatial Layout & Grid Architecture](#4-spatial-layout--grid-architecture)
5. [Component-by-Component UX Specification](#5-component-by-component-ux-specification)
   - [5.1 Navigation Header](#51-navigation-header)
   - [5.2 Hero & Telemetry Metric Cards](#52-hero--telemetry-metric-cards)
   - [5.3 Live Ticker Marquee Ribbon](#53-live-ticker-marquee-ribbon)
   - [5.4 Interactive Satellite Map Workspace](#54-interactive-satellite-map-workspace)
   - [5.5 Primary Suspect Candidate Card](#55-primary-suspect-candidate-card)
   - [5.6 Real-Time Incident Alert Stream](#56-real-time-incident-alert-stream)
   - [5.7 Vessel Trajectory Correlation Matrix](#57-vessel-trajectory-correlation-matrix)
   - [5.8 Satellite Oil Spill News & Incident Reports](#58-satellite-oil-spill-news--incident-reports)
   - [5.9 Forensic Dossier Modal Dialog](#59-forensic-dossier-modal-dialog)
   - [5.10 Fullscreen Map Overlay](#510-fullscreen-map-overlay)
6. [Interactive States & Micro-Interactions](#6-interactive-states--micro-interactions)
7. [Information Architecture & User Flows](#7-information-architecture--user-flows)
8. [Responsive Behavior & Breakpoints](#8-responsive-behavior--breakoints)
9. [Accessibility (a11y) & Usability Principles](#9-accessibility-a11y--usability-principles)

---

## 1. Design Philosophy & Aesthetic Direction

The user interface of AquaTrace moves away from standard generic SaaS dashboards (rounded pill buttons, soft gradient blues, generic cards). Instead, it adopts a **Neo-Brutalist Tactical Telemetry System** blended with high-end **editorial typography**:

```
        ┌────────────────────────────────────────────────────────────┐
        │                 AQUATRACE DESIGN IDENTITY                  │
        ├─────────────────────────────┬──────────────────────────────┤
        │  Neo-Brutalist Structure    │  Editorial Typography        │
        │  • Hard 2px solid borders   │  • Syne font (Bold weights)  │
        │  • Offset hard drop shadows │  • Instrument Serif italics  │
        │  • Crisp 0px border-radius  │  • Space Mono data telemetry │
        │  • Functional high contrast │  • Plus Jakarta Sans body    │
        └─────────────────────────────┴──────────────────────────────┘
```

### Core Design Pillars:
* **Tactical Transparency**: Information must be immediately legible under high stress. Numbers, timestamps, and coordinates are rendered in high-contrast monospaced typography.
* **Forensic Defensibility**: Colors and badges explicitly convey confidence thresholds (Red = High Probability, Amber = Medium, Green = Validated).
* **Industrial Durability**: Heavy black borders (`#111111`) and offset rectangular shadows create a tactile, hardware-like visual presence inspired by naval navigation instruments.

---

## 2. Color Palette & Token System

The color system is defined in `frontend/css/main.css` and extended inside Tailwind CSS configuration.

```mermaid
flowchart LR
    Cream["Cream (#F6F4EE)\nCanvas / Base"] --- Stark["Stark Black (#111111)\nBorders & Shadows"]
    Stark --- DarkNavy["Dark Navy (#0F2537)\nHeaders & Contrast"]
    DarkNavy --- SkyBlue["Sky Blue (#00A8E8)\nPrimary Brand & Accents"]
    SkyBlue --- Semantic["Semantic Status\nRed / Amber / Green"]
```

### 2.1 Core Brand Colors

| Token Name | HEX Code | CSS Variable | Semantic Usage |
| :--- | :--- | :--- | :--- |
| **Cream** | `#F6F4EE` | `--color-cream` | Canvas background, table hover row, card background accent |
| **Stark Black** | `#111111` | `--color-stark` | 2px component borders, brutalist drop shadows, text primary |
| **Dark Navy** | `#0F2537` | `--color-darknavy` | Table header background, logo backdrop, incident report ID badge |
| **Sky Blue** | `#00A8E8` | `--color-skyblue` | Brand focus, primary CTA buttons, active slick polygon stroke |
| **Desert Sand** | `#D4A373` | `--color-sand` | Secondary nautical accents and tertiary highlights |
| **Slate Body** | `#2B2D42` | `--color-slate` | Paragraph descriptions, high-legibility explanatory copy |

### 2.2 Semantic & Attribution Badges

| State | HEX Code | Class Name | Meaning |
| :--- | :--- | :--- | :--- |
| **Critical / High Alert** | `#EF4444` | `.aq-badge--high` | Attribution confidence $\ge 80\%$, active oil slick |
| **Caution / Moderate** | `#FBBF24` | `.aq-badge--medium` | Attribution confidence $50\% - 79\%$, anomalous speed |
| **Low Confidence** | `#E5E7EB` | `.aq-badge--low` | Marginal correlation, peripheral vessel |
| **Online / Operational** | `#10B981` | `.aq-badge--live` | Satellite feed online, AIS live stream synced |

### 2.3 Brutalist Shadow Tokens
* **Standard Brutal**: `4px 4px 0px #111111` (Applied to primary buttons, metric cards, and panel wrappers)
* **Large Brutal**: `6px 6px 0px #111111` (Applied to prominent modals and hero elements)
* **Accent Brutal**: `4px 4px 0px #00A8E8` (Applied to focus states and highlighted CTAs)

---

## 3. Typography Hierarchy

AquaTrace uses a purposeful 4-font typographic scale:

| Font Family | Weights Used | Purpose & UI Role |
| :--- | :--- | :--- |
| **Syne** | `700`, `800` | High-impact page titles, metric card numbers, brand logo, report IDs |
| **Instrument Serif** | `400 Italic` | Editorial accentuation in the hero section (*"WATCHING."*) |
| **Space Mono** | `400`, `700` | AIS telemetry, coordinates, IMO numbers, timestamps, system status pills |
| **Plus Jakarta Sans** | `400`, `500`, `600` | Human-readable prose, card descriptions, explanatory labels |

---

## 4. Spatial Layout & Grid Architecture

The main interface is structured as an asymmetrical, data-dense single page:

```
┌────────────────────────────────────────────────────────────────────────┐
│  HEADER: Logo (Dish Icon) | Status Indicator | Dashboard Dropdown Menu  │
├────────────────────────────────────────────────────────────────────────┤
│  HERO SECTION: Editorial Title ("THE OCEAN IS WATCHING") + 4 Stat Cards │
├────────────────────────────────────────────────────────────────────────┤
│  MARQUEE RIBBON: Continuous 22s ticker of real-time satellite passes   │
├────────────────────────────────────────────────────────────────────────┤
│  MAIN WORKSPACE (2/3 + 1/3 Grid):                                      │
│  ┌─────────────────────────────────┬─────────────────────────────────┐  │
│  │                                 │ HIGHEST-RANKED CANDIDATE CARD   │  │
│  │  INTERACTIVE SATELLITE MAP      │ (MV Seamariner - 94% Confidence)│  │
│  │  (Leaflet + Esri World Imagery) ├─────────────────────────────────┤  │
│  │  [Dataset Switcher | Fullscreen]│ REAL-TIME INCIDENT ALERT STREAM │  │
│  │                                 │ (Chronological warning stream)  │  │
│  │  [► Launch Live AIS Radar]      │                                 │  │
│  └─────────────────────────────────┴─────────────────────────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│  VESSEL TRAJECTORY CORRELATION MATRIX (Full-width Filterable Table)     │
├────────────────────────────────────────────────────────────────────────┤
│  LATEST OIL SPILL REPORTS & SATELLITE TELEMETRY FEED (News Grid)       │
├────────────────────────────────────────────────────────────────────────┤
│  FOOTER: Institutional disclaimer, mission statement, and credits      │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Component-by-Component UX Specification

### 5.1 Navigation Header
* **Height**: `80px` (`h-20`), sticky to the top of the viewport (`z-index: 50`).
* **Branding**:
  - Dark Navy square badge with Stark Black 2px border and Sky Blue satellite dish icon.
  - Primary text: `AquaTrace` in Syne 800 with `Trace` highlighted in Sky Blue.
  - Subtitle badge: `SAR + AIS TRACKER` in monospaced caps.
* **Telemetry Indicators**:
  - `SENTINEL-1 ONLINE`: Pulsing emerald status dot with a white framed brutalist box.
* **Dashboard Dropdown**:
  - Sky Blue action button with caret indicator.
  - Reveals quick access to the **3D Live AIS Tracker (MapLibre)** and the **Who Discharged (Attribution Report)**.

### 5.2 Hero & Telemetry Metric Cards
* **Headline**: *"THE OCEAN IS WATCHING."* (`font-syne font-extrabold text-7xl`). The word "WATCHING." is rendered in italicized Instrument Serif with a 4px Sky Blue underline.
* **4-Column Metric Grid**:
  1. **Active Slick Plumes**: Count `07` with `+2 new in Red Sea` delta.
  2. **Monitored Area**: `1,450 km²` with 24/7 radar surveillance label.
  3. **Correlated Vessels**: `32+` AIS trajectory matched.
  4. **Attribution Confidence**: `99.8%` validated by ML engine.
* **Hover Interaction**: Cards translate up `4px` with brutalist shadow persistence.

### 5.3 Live Ticker Marquee Ribbon
* **Animation**: CSS `@keyframes marquee` running continuously at 22 seconds per cycle.
* **Hover State**: Pauses on cursor hover (`animation-play-state: paused`) so analysts can read alerts.
* **Content**: Real-time ticker items with warning icons, UTC timestamps, and incident coordinates.

### 5.4 Interactive Satellite Map Workspace
* **Container**: Occupies 2 columns of the 3-column desktop grid.
* **Controls Bar**:
  - Dark header bar with data selector dropdown (`Data 1` / `Data 2`).
  - Fullscreen toggle button.
* **Tile Provider**: Esri World Imagery high-resolution satellite raster.
* **Overlays**:
  - **Oil Slick Polygon**: Sky Blue stroke (`#00A8E8`) with 45% translucent fill.
  - **Suspect AIS Tracks**: Dashed red lines (`#EF4444`) showing ship historical navigation.
* **CTA Bar**: *"Live AIS Radar"* launcher button mounted directly below the map.

### 5.5 Primary Suspect Candidate Card
* **Header**: Tagged with `Highest-Ranked Candidate` and `Attribution Confidence 94%` alert badge.
* **Ship Avatar**: Dark Navy square containing a Sky Blue vessel icon.
* **Identification**: Vessel name (MV SEAMARINER), IMO number, flag state, and ship type.
* **Telemetry Metrics**:
  - Slick Origin Time (e.g., `04:32 UTC`)
  - Distance from origin (`0.4 Nautical Miles`)
  - Estimated slick extent (`14.5 sq. km`)
* **Primary Action**: *"View Full Incident Dossier"* button that triggers the modal.

### 5.6 Real-Time Incident Alert Stream
* Monospaced live event feed displaying incoming telemetry notifications.
* Max-height constrained container (`220px`) with a styled custom scrollbar.
* Automatically updates as new correlation events are detected.

### 5.7 Vessel Trajectory Correlation Matrix
* **Layout**: Full-width data table styled as a naval tactical log.
* **Columns**:
  - `RANK` (#1, #2, #3...)
  - `VESSEL NAME`
  - `IMO / MMSI`
  - `FLAG`
  - `LAST AIS POS` (Lat/Lon coordinates)
  - `SPEED (KTS)`
  - `ATTRIBUTION CONFIDENCE` (Color-coded badge: High / Med / Low)
  - `ACTION` (Direct inspect button)
* **Search / Filter Toolbar**: Real-time input field to search vessels by name or IMO number.

### 5.8 Satellite Oil Spill News & Incident Reports
* Integrates live environmental news from Google News RSS via `/api/v1/news`.
* Shows real satellite-detected incident cards with report ID, slick area, sensor name (e.g., Sentinel-2C, Landsat-8), and external source links.

### 5.9 Forensic Dossier Modal Dialog
* **Backdrop**: Stark black overlay with 82% opacity and `4px` blur filter.
* **Dialog Container**: Centered brutalist white card with thick 2px black border and `6px` shadow.
* **Content**:
  - Incident header with report ID and date.
  - Two-column grid comparing Satellite SAR measurements with Vessel AIS trajectory metrics.
  - Detailed narrative telemetry log explaining drift vector correlation.
  - Action footer with *"Close Window"* and *"Export Dossier (Demo PDF)"*.

### 5.10 Fullscreen Map Overlay
* Full viewport takeover (`#fullscreen-map-overlay`) for command center displays or projection screens.
* Dedicated secondary Leaflet map instance initialized dynamically to prevent map tile clipping bugs.

---

## 6. Interactive States & Micro-Interactions

```mermaid
stateDiagram-v2
    [*] --> Idle: Page Load
    Idle --> CardHover: Mouse Enters Metric Card (Translate -4px)
    CardHover --> Idle: Mouse Leaves
    Idle --> ModalOpen: Click 'View Full Dossier'
    ModalOpen --> ModalClosed: Click '✕' or Backdrop
    ModalClosed --> Idle
    Idle --> FullscreenActive: Click 'Expand Full View'
    FullscreenActive --> Idle: Click 'Close'
```

1. **Button Hover**:
   - `bg-skyblue` buttons invert or darken to `#0090C8` on hover.
   - Text selection is highlighted in Sky Blue (`::selection { background: #00A8E8; color: #111111; }`).
2. **Scrollbar Design**:
   - Custom `8px` industrial scrollbar with cream track, stark black border, and dark navy thumb.
3. **Data Refresh**:
   - Switching datasets in the `#data-selector` instantly updates map layers and candidate statistics without full page reload.

---

## 7. Information Architecture & User Flows

### Primary User Persona: Maritime Pollution Investigator
* **Goal**: Determine whether an offshore slick is actionable and collect defensible proof against the offending vessel.

```mermaid
sequenceDiagram
    actor Investigator as Analyst
    participant Hero as 1. Hero & Metrics
    participant Map as 2. Satellite Map Layer
    participant Card as 3. Suspect Card
    participant Matrix as 4. Correlation Matrix
    participant Dossier as 5. Dossier Modal

    Investigator->>Hero: Assesses active slick count and confidence metrics
    Investigator->>Map: Inspects slick geometry and vessel track intersections
    Investigator->>Card: Reviews Top Candidate (MV Seamariner, 94% match)
    Investigator->>Matrix: Compares speeds and distances of secondary vessels
    Investigator->>Dossier: Clicks 'View Full Dossier' to review legal evidence & export report
```

---

## 8. Responsive Behavior & Breakpoints

The layout uses Tailwind's mobile-first responsive framework:

| Breakpoint | Width | Layout Adjustments |
| :--- | :--- | :--- |
| **Mobile (`< 640px`)** | 320px–639px | • Header status pill hidden to conserve space.<br>• Metric cards convert to a 2-column grid.<br>• Map and Candidate Card stack vertically.<br>• Table enables horizontal touch scrolling (`overflow-x-auto`). |
| **Tablet (`640px - 1024px`)** | 640px–1023px | • Header reveals online pill.<br>• Metric cards expand to 4-column layout.<br>• Workspaces maintain stacked layout with increased padding. |
| **Desktop (`≥ 1024px`)** | 1024px+ | • Asymmetric 3-column layout (2 cols Map + 1 col Suspect Card).<br>• Full expanded typography in Hero section (`text-7xl`). |

---

## 9. Accessibility (a11y) & Usability Principles

1. **Contrast Ratios**:
   - Stark Black on Cream background provides a contrast ratio exceeding **16:1** (far exceeding WCAG AAA standards of 7:1).
   - Sky Blue (`#00A8E8`) on Dark Navy (`#0F2537`) provides a contrast ratio exceeding **4.8:1** (meets WCAG AA for large text/icons).
2. **Reduced Motion**:
   - The marquee ribbon pauses automatically on mouse hover, allowing users with cognitive or vestibular sensitivities to read text easily.
3. **Keyboard Navigation**:
   - All interactive controls, selects, and buttons maintain standard focus outlines.
   - Escape key listener configured for closing the modal overlay.
4. **Semantic Structure**:
   - Proper hierarchical nesting using `<header>`, `<main>`, `<section>`, `<article>`, and `<footer>` tags.
