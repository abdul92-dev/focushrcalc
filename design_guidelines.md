# Advanced Focus Block Calculator - Design Guidelines

## Design Approach
**Reference-Based Approach**: Notion-inspired design system
- Clean, minimal interface with sophisticated typography
- Muted color palette emphasizing content over decoration
- Card-based layouts with subtle shadows and rounded corners
- Generous whitespace and logical information hierarchy

## Core Design Elements

### Color Palette
**Light Mode:**
- Primary: 220 14% 96% (background)
- Secondary: 220 13% 91% (cards)
- Text: 220 9% 46% (primary text)
- Accent: 217 91% 60% (focus elements)

**Dark Mode:**
- Primary: 220 13% 18% (background)
- Secondary: 220 13% 23% (cards)
- Text: 220 5% 65% (primary text)
- Accent: 217 91% 60% (focus elements)

### Typography
- Primary: Inter (Google Fonts)
- Headings: 600-700 weight, generous line height
- Body: 400-500 weight, comfortable reading size
- Code/Data: SF Mono fallback to monospace

### Layout System
- Tailwind spacing units: 2, 4, 6, 8, 12, 16
- Container max-width: 5xl (1024px)
- Card padding: p-6 to p-8
- Section spacing: gap-8 to gap-12

### Component Library

**Forms:**
- Input fields with subtle borders and focus states
- Floating labels or clean inline labels
- Validation states with gentle color feedback
- Form sections organized in logical groups

**Cards & Data Display:**
- Subtle shadows (shadow-sm to shadow-md)
- Rounded corners (rounded-lg)
- Focus block schedule displayed as timeline cards
- Results presented in organized grid layouts

**Navigation & Actions:**
- Primary buttons with solid fills
- Secondary buttons with outline styles
- Export button prominently placed
- Subtle hover animations (scale-105, opacity changes)

**Interactive Elements:**
- Focus block time slots as clickable/selectable cards
- Schedule visualization with day-by-day breakdown
- Progress indicators for multi-day tasks
- Clear visual feedback for user actions

### Animations
- Minimal, purposeful animations using Framer Motion
- Card entrance animations (fade-in, slide-up)
- Form state transitions
- PDF export loading states

## Key Features Layout

**Main Interface:**
- Left panel: Task input form with clean field organization
- Right panel: Live calculation results and schedule preview
- Responsive design collapses to single column on mobile

**Results Display:**
- Schedule cards showing daily focus blocks
- Completion timeline with visual progress
- Summary statistics in clean data cards
- Export functionality prominently accessible

The design emphasizes productivity and focus, matching Notion's philosophy of clean, distraction-free interfaces that enhance rather than hinder user workflow.