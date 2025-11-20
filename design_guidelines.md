# Design Guidelines: 古文単語クラス対抗戦 (Classical Japanese Vocabulary Quiz)

## Design Approach

**Hybrid: Material Design Foundation + Japanese Classical Aesthetic**

Drawing inspiration from educational platforms like Duolingo and Quizlet for gamification patterns, combined with traditional Japanese visual language to honor the subject matter. The design balances playful engagement with scholarly seriousness.

**Core Principles:**
- Traditional meets modern: Classical Japanese aesthetics with contemporary UI patterns
- Clarity over decoration: Information hierarchy must be crystal clear during timed gameplay
- Celebratory feedback: Immediate, joyful visual responses to correct answers
- Respectful competition: Rankings presented with dignity, not aggression

---

## Typography

**Font Families:**
- **Primary (Japanese/Headers)**: 'Zen Old Mincho', serif - for titles, question words, traditional elements
- **Secondary (UI/Body)**: System font stack (sans-serif) - for buttons, scores, timer, explanations
- **Monospace**: For numerical scores, timers, rankings

**Hierarchy:**
- Game title: 2.5rem-4rem, font-black, wide letter-spacing
- Question word (古文): 2rem-3rem, Zen Old Mincho, centered
- Answer options: 1rem-1.25rem, system sans, comfortable line-height
- Timer/Score: 1.25rem-1.5rem, bold, monospace feel
- Body text: 0.875rem-1rem, regular weight

---

## Layout System

**Spacing Scale:** Tailwind units of **2, 3, 4, 6, 8, 12** (e.g., p-4, gap-6, mb-8)

**Container Strategy:**
- Maximum width: `max-w-md` (448px) for single-column quiz interface
- Padding: p-4 on mobile, p-6 on tablet, p-8 on desktop
- Card-based layout: All major UI sections in rounded cards with generous padding
- Vertical rhythm: Consistent mb-6 to mb-8 between major sections

**Screen States:**
- Start screen: Centered, single-column card
- Playing: Full-height with fixed header (score/lives/timer) and scrollable question area
- Results: Scrollable leaderboard with sticky player score at top

---

## Component Library

### Cards & Containers
- **Primary Game Card**: white/90 opacity, rounded-3xl, shadow-xl, border-4 border-double (traditional frame aesthetic)
- **Info Cards**: Nested cards with rounded-lg or rounded-xl, lighter borders (border-2), subtle background tints
- **Accent Bar**: 2px gradient stripe (purple-yellow-purple) at card top edges for traditional scroll-like appearance

### Buttons
- **Primary CTA**: Full-width, bg-purple-700, text-xl, py-4, rounded-xl, shadow-lg with transform hover:scale-105
- **Answer Options**: Full-width, minimum py-3, rounded-lg, border-2, tap-friendly sizing (min-h-14)
- States: Default (bg-white, border-purple-200), Hover (border-purple-400), Correct (bg-green-100, border-green-500), Wrong (bg-red-100, border-red-500)

### Score & Status Elements
- **Lives Display**: Horizontal row of heart/circle icons, filled/outlined states
- **Timer Bar**: Linear progress bar or circular countdown, color shifts (green → yellow → red) as time depletes
- **Combo Indicator**: Badge with fire/star icon, appears at ≥3 combo, animated entrance
- **Score Counter**: Large, monospace, with "+XXX" floating animations on correct answers

### Leaderboard
- **Rank Cards**: Alternating subtle background (white/purple-50), flex layout with rank number (bold, fixed width), name (truncate), score (monospace, right-aligned)
- **Top 3 Medals**: Gold/silver/bronze visual treatment (background gradient or icon)
- **Player Highlight**: When player appears in list, use border-2 border-yellow-400 with subtle glow

### Input Fields
- **Name Input**: Rounded-lg, border-2 border-purple-200, focus:border-purple-500, py-3 px-4, text-center for name entry

### Feedback Overlays
- **Correct Answer**: Green checkmark icon, scale-in animation, "正解!" text
- **Wrong Answer**: Red X icon, shake animation, show correct answer briefly
- Feedback appears as overlay on selected option, not full-screen modal

---

## Visual Elements

### Decorative Patterns
- **Background**: Cream/parchment base (#fdfbf7) with subtle dot grid pattern (radial-gradient) mimicking traditional Japanese paper texture
- **Borders**: Use double borders (border-double) for main containers to evoke scroll/frame aesthetic
- **Gradients**: Purple-yellow gradients for accent elements (top bars, progress fills)

### Icons
Use **Lucide Icons** (already in code):
- Trophy, Star (rankings, achievements)
- Heart/Circle (lives)
- CheckCircle, XCircle (feedback)
- BookOpen, Sparkles (decorative accents)
- Play, RotateCcw (game controls)

### Animations
**Minimal and purposeful only:**
- Button hover: scale-105 transform
- Correct answer: scale-in entrance (0.5s)
- Wrong answer: horizontal shake (0.3s)
- Combo badge: bounce entrance
- Score increment: floating "+XXX" with fade-out
- NO: Constant pulsing, spinning elements, or distracting background motion

---

## Images

**None required.** This quiz interface relies on clean typography and iconography. The background texture pattern provides sufficient visual interest without competing with educational content.

**Optional decorative enhancement**: Small traditional Japanese motif (cherry blossom, wave pattern) as subtle watermark in card corners, but keep very subtle (10-15% opacity) to avoid distraction during timed gameplay.