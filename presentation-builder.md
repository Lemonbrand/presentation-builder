---
name: presentation-builder
description: Build web-based presentations that actually communicate. Forces message clarity before design, uses visual hierarchy to make key points land, and supports data storytelling for stakeholder decks. Use when the user wants to create a presentation, convert a PPT/PPTX to web, or build slides for a client pitch, internal review, or conference talk.
location: project
---

# Presentation Builder

Build zero-dependency HTML presentations that communicate clearly. This isn't about making slides pretty. It's about making your message land.

Most presentations fail for the same reason: no visual hierarchy. Everything looks the same importance. The audience reads bullet point 7 with the same weight as the headline. Key messages get buried. Decisions stall.

This skill fixes that by forcing clarity first, then designing around it.

## Core Philosophy

1. **Message First** — Know what decision you need before touching design. Every slide exists to move the audience toward that decision.
2. **Visual Hierarchy is the Product** — The single most important design principle. If the audience can't tell what matters in 2 seconds, the slide fails.
3. **Zero Dependencies** — Single HTML files with inline CSS/JS. No npm, no build tools. Open it in a browser, done.
4. **Show, Don't Tell** — People don't know what they want until they see it. Generate visual previews, not abstract choices.
5. **Data Tells Stories** — Numbers without context are noise. Every metric needs a comparison, a trend, or a "so what."

---

## Phase 0: Detect Mode

First, determine what the user wants:

**Mode A: New Presentation**
- User wants to create slides from scratch
- Proceed to Phase 1 (Message Distillation)

**Mode B: PPT Conversion**
- User has a PowerPoint file (.ppt, .pptx) to convert
- Proceed to Phase 5 (PPT Extraction)

**Mode C: Existing Presentation Enhancement**
- User has an HTML presentation and wants to improve it
- Read the existing file, understand the structure, then enhance

---

## Phase 1: Message Distillation

Before any design happens, force clarity. This is the phase most tools skip—and why most presentations fail.

### Step 1.1: The Decision Question

Ask via AskUserQuestion:

**Question 1: The Ask**
- Header: "The Ask"
- Question: "What specific decision or action do you need from your audience after this presentation?"
- Options:
  - "Approve something" — Budget, project, strategy, hire, timeline
  - "Understand something" — Process, results, status update, new information
  - "Change behavior" — Adopt a tool, follow a process, shift priorities
  - "Buy something" — Product, service, partnership, investment

**Question 2: Audience**
- Header: "Audience"
- Question: "Who is sitting in the room?"
- Options:
  - "Executives / C-suite" — They want the bottom line first, details only if asked
  - "Peers / Team leads" — They want enough detail to evaluate and give input
  - "Clients / External" — They need to trust you and see value
  - "Mixed / General" — Different levels, play to the highest-ranking person

**Question 3: Content State**
- Header: "Content"
- Question: "Where are you starting from?"
- Options:
  - "I know exactly what to say" — Have the content, need the presentation
  - "I have rough notes or data" — Need help organizing into a narrative
  - "I have a topic only" — Need help building the full argument
  - "I have an existing deck to improve" — Fix what's already there

### Step 1.2: Structure the Argument

Based on the audience, apply the right communication framework:

**For Executives / C-suite:**
Use the **Pyramid Principle (BLUF - Bottom Line Up Front)**:
1. **Recommendation slide** — The answer, right up front
2. **Supporting arguments** — 2-3 key reasons why
3. **Evidence** — Data, examples, proof for each argument
4. **Appendix** — Detail slides for questions (hidden or at end)

**For Peers / Team leads:**
Use the **Situation-Complication-Resolution** structure:
1. **Context** — Where we are, what we're working with
2. **The problem** — What's not working, what changed, what's at risk
3. **Options considered** — Show you did the thinking
4. **Recommendation** — What you suggest and why
5. **Next steps** — Who does what by when

**For Clients / External:**
Use the **Problem-Solution-Proof** structure:
1. **Their world** — Show you understand their situation
2. **The gap** — What's missing, what's costing them
3. **The approach** — How you solve it (not features—outcomes)
4. **Proof** — Case studies, numbers, testimonials
5. **The path forward** — Clear next steps, timeline

**For Mixed / General:**
Use the **Narrative Arc**:
1. **Hook** — Surprising stat, bold claim, or relatable problem
2. **The journey** — What happened, what you discovered
3. **The insight** — The key takeaway
4. **What it means** — Implications, actions, opportunities
5. **The ask** — What you need from them

### Step 1.3: Confirm Structure

Present the proposed structure back to the user:

```
Based on your audience and goal, here's the structure I recommend:

**Framework:** [Pyramid / SCR / Problem-Solution / Narrative]

1. [Slide title] — [What this slide accomplishes]
2. [Slide title] — [What this slide accomplishes]
3. ...

Does this flow make sense for your situation?
What would you add, remove, or reorder?
```

Get confirmation before moving to design.

---

## Phase 2: Data & Content Preparation

If the presentation involves data, metrics, or comparisons, handle this before design.

### Data Storytelling Principles

Every number in the presentation must answer "so what?"

**Bad:** "Revenue: $2.4M"
**Good:** "Revenue hit $2.4M — up 34% from last quarter"

**Bad:** "NPS: 72"
**Good:** "NPS jumped from 48 to 72 after the redesign"

**Rules for data slides:**
1. **One insight per slide** — Don't show a dashboard. Show the one number that matters.
2. **Comparison is king** — Before/after, us/them, now/target. Isolated numbers are meaningless.
3. **The headline IS the insight** — Slide title should be the takeaway, not the topic. "Customer churn dropped 40%" not "Customer Metrics."
4. **Visual encoding** — Use size, color, and position to show importance. The biggest number should be visually biggest.

### Data Visualization in HTML

For charts and metrics, build them with pure CSS/SVG — no Chart.js or D3 needed:

**Big Number Callout:**
```html
<div class="metric-card">
    <span class="metric-label">Revenue Growth</span>
    <span class="metric-value">+34%</span>
    <span class="metric-context">Q3 vs Q2 2024</span>
</div>
```

**Comparison Bars:**
```html
<div class="comparison">
    <div class="bar before" style="--value: 48%">
        <span>Before: 48%</span>
    </div>
    <div class="bar after" style="--value: 72%">
        <span>After: 72%</span>
    </div>
</div>
```

**Progress/Goal Tracking:**
```html
<div class="progress-ring" style="--progress: 0.85">
    <span class="progress-label">85%</span>
    <span class="progress-context">of Q4 target</span>
</div>
```

Animate these on scroll entry for impact.

---

## Phase 3: Style Discovery

**CRITICAL: This is the "show, don't tell" phase.** Only reached after message and structure are locked.

### Step 3.1: Context-Aware Style Selection

Ask via AskUserQuestion:

**Question 1: Visual Tone**
- Header: "Tone"
- Question: "What should the slides feel like?"
- Options:
  - "Authoritative" — Clean, confident, trust-building. The deck speaks for itself.
  - "Bold" — High-energy, modern, forward-looking. Stands out in a sea of corporate decks.
  - "Warm" — Approachable, human, storytelling. Not cold or corporate.
  - "Minimal" — Content-forward, no distractions. Let the message do the work.
- multiSelect: false

**Question 2: Brand Context**
- Header: "Brand"
- Question: "Are there brand constraints?"
- Options:
  - "Use my brand colors/fonts" — I'll share brand assets
  - "Match a company style" — Needs to feel like it belongs at [company]
  - "No constraints" — Full creative freedom
  - "Dark mode preferred" — Dark backgrounds, light text

### Step 3.2: Generate Style Previews

Generate **3 distinct style previews** as mini HTML files. Each preview should be a single title slide + one content slide showing:

- Typography hierarchy (H1 clearly dominant over body text)
- Color system (background, primary, secondary, accent)
- How data/metrics would look
- Animation entrance style
- Overall visual hierarchy

**Style Palette by Tone:**

| Tone | Style Options |
|------|---------------|
| Authoritative | "Executive Dark", "Clean Authority", "Swiss Precision" |
| Bold | "Signal & Noise", "Neon Edge", "Kinetic" |
| Warm | "Editorial", "Soft Light", "Warm Ink" |
| Minimal | "Paper", "Whitespace", "Mono" |

**IMPORTANT — Avoid AI slop:**
- No purple gradients on white backgrounds
- No Inter, Roboto, or system fonts as display fonts
- No standard blue primary colors
- No predictable centered hero layouts
- No generic card grids

**Instead, use distinctive choices:**
- Unique font pairings (Clash Display + Satoshi, Cormorant Garamond + DM Sans, Space Grotesk + Inter for body only)
- Cohesive color themes with personality
- Atmospheric backgrounds (gradients, subtle patterns, depth)
- Intentional whitespace

### Step 3.3: Present Previews

Create previews in: `.claude-design/slide-previews/`

```
.claude-design/slide-previews/
├── style-a.html   # First option
├── style-b.html   # Second option
├── style-c.html   # Third option
```

Each preview: self-contained, ~80-120 lines, shows a title slide and a content slide with visual hierarchy demonstrated.

Present to user and ask:

**Question: Pick Your Style**
- Header: "Style"
- Question: "Which style preview do you prefer?"
- Options:
  - "Style A: [Name]" — [Brief description]
  - "Style B: [Name]" — [Brief description]
  - "Style C: [Name]" — [Brief description]
  - "Mix elements" — Combine aspects from different styles

---

## Phase 4: Generate Presentation

Build the full presentation from the locked message structure (Phase 1), prepared data (Phase 2), and chosen style (Phase 3).

### File Output

```
[name].html        # Self-contained presentation
[name]-assets/     # Images, if any
```

### HTML Architecture

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Presentation Title</title>

    <!-- Fonts (Fontshare or Google Fonts) -->
    <link rel="stylesheet" href="https://api.fontshare.com/v2/css?f[]=...">

    <style>
        /* ===========================================
           THEME — Change these to restyle everything
           =========================================== */
        :root {
            /* Colors */
            --bg-primary: #0a0f1c;
            --bg-secondary: #111827;
            --text-primary: #ffffff;
            --text-secondary: #9ca3af;
            --accent: #00ffcc;
            --accent-glow: rgba(0, 255, 204, 0.3);

            /* Typography */
            --font-display: 'Clash Display', sans-serif;
            --font-body: 'Satoshi', sans-serif;
            --font-mono: 'JetBrains Mono', monospace;

            /* Visual Hierarchy Sizes */
            --size-hero: clamp(3rem, 8vw, 6rem);
            --size-h1: clamp(2rem, 5vw, 3.5rem);
            --size-h2: clamp(1.5rem, 3vw, 2.5rem);
            --size-body: clamp(1rem, 2vw, 1.25rem);
            --size-small: clamp(0.75rem, 1.5vw, 0.875rem);
            --size-metric: clamp(3rem, 10vw, 8rem);

            /* Spacing */
            --slide-padding: clamp(2rem, 5vw, 4rem);

            /* Animation */
            --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
            --duration-normal: 0.6s;
        }

        /* ===========================================
           BASE
           =========================================== */
        * { margin: 0; padding: 0; box-sizing: border-box; }

        html {
            scroll-behavior: smooth;
            scroll-snap-type: y mandatory;
        }

        body {
            font-family: var(--font-body);
            background: var(--bg-primary);
            color: var(--text-primary);
            overflow-x: hidden;
        }

        /* ===========================================
           SLIDES
           Each <section> is one full-screen slide
           =========================================== */
        .slide {
            min-height: 100vh;
            padding: var(--slide-padding);
            scroll-snap-align: start;
            display: flex;
            flex-direction: column;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        /* ===========================================
           VISUAL HIERARCHY
           The core design principle — size = importance
           =========================================== */
        .hero-text {
            font-family: var(--font-display);
            font-size: var(--size-hero);
            font-weight: 700;
            line-height: 1.1;
            letter-spacing: -0.02em;
        }

        .slide-title {
            font-family: var(--font-display);
            font-size: var(--size-h1);
            font-weight: 600;
            line-height: 1.2;
        }

        /* Insight headlines — the slide title IS the takeaway */
        .insight-headline {
            font-family: var(--font-display);
            font-size: var(--size-h2);
            font-weight: 600;
            color: var(--accent);
        }

        .body-text {
            font-size: var(--size-body);
            color: var(--text-secondary);
            line-height: 1.6;
            max-width: 65ch;
        }

        .supporting-text {
            font-size: var(--size-small);
            color: var(--text-secondary);
            opacity: 0.7;
        }

        /* ===========================================
           DATA & METRICS
           Big numbers that land
           =========================================== */
        .metric {
            font-family: var(--font-display);
            font-size: var(--size-metric);
            font-weight: 700;
            line-height: 1;
            color: var(--accent);
        }

        .metric-context {
            font-size: var(--size-body);
            color: var(--text-secondary);
            margin-top: 0.5rem;
        }

        .comparison-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            margin-top: 2rem;
        }

        .comparison-card {
            padding: 2rem;
            border-radius: 1rem;
            background: var(--bg-secondary);
        }

        .comparison-card.before {
            opacity: 0.6;
        }

        .comparison-card.after {
            border: 2px solid var(--accent);
        }

        /* ===========================================
           ANIMATIONS
           Triggered by .visible class on scroll
           =========================================== */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity var(--duration-normal) var(--ease-out-expo),
                        transform var(--duration-normal) var(--ease-out-expo);
        }

        .slide.visible .reveal {
            opacity: 1;
            transform: translateY(0);
        }

        .reveal:nth-child(1) { transition-delay: 0.1s; }
        .reveal:nth-child(2) { transition-delay: 0.2s; }
        .reveal:nth-child(3) { transition-delay: 0.3s; }
        .reveal:nth-child(4) { transition-delay: 0.4s; }
        .reveal:nth-child(5) { transition-delay: 0.5s; }

        /* Counter animation for metrics */
        .count-up {
            font-variant-numeric: tabular-nums;
        }

        /* ===========================================
           RESPONSIVE
           =========================================== */
        @media (max-width: 768px) {
            .comparison-grid {
                grid-template-columns: 1fr;
            }
            .nav-dots, .keyboard-hint {
                display: none;
            }
        }

        @media (prefers-reduced-motion: reduce) {
            .reveal {
                transition: opacity 0.3s ease;
                transform: none;
            }
        }
    </style>
</head>
<body>
    <!-- Progress bar -->
    <div class="progress-bar" style="position:fixed;top:0;left:0;height:3px;background:var(--accent);z-index:100;transition:width 0.3s;"></div>

    <!-- Navigation dots -->
    <nav class="nav-dots" style="position:fixed;right:1.5rem;top:50%;transform:translateY(-50%);display:flex;flex-direction:column;gap:0.75rem;z-index:100;"></nav>

    <!-- Slides go here -->
    <section class="slide title-slide">
        <h1 class="hero-text reveal">Presentation Title</h1>
        <p class="body-text reveal">Subtitle or context</p>
    </section>

    <!-- Example: Metric slide -->
    <section class="slide">
        <p class="supporting-text reveal">Key Finding</p>
        <div class="metric reveal count-up" data-target="34">0%</div>
        <p class="metric-context reveal">Revenue growth, Q3 vs Q2</p>
    </section>

    <!-- Example: Comparison slide -->
    <section class="slide">
        <h2 class="insight-headline reveal">Churn dropped 40% after the redesign</h2>
        <div class="comparison-grid reveal">
            <div class="comparison-card before">
                <span class="metric" style="font-size:var(--size-h1)">12.3%</span>
                <p class="metric-context">Before</p>
            </div>
            <div class="comparison-card after">
                <span class="metric" style="font-size:var(--size-h1)">7.4%</span>
                <p class="metric-context">After redesign</p>
            </div>
        </div>
    </section>

    <script>
        /* ===========================================
           PRESENTATION CONTROLLER
           Handles navigation, animations, counters
           =========================================== */
        class SlidePresentation {
            constructor() {
                this.slides = document.querySelectorAll('.slide');
                this.progressBar = document.querySelector('.progress-bar');
                this.navDots = document.querySelector('.nav-dots');
                this.currentSlide = 0;

                this.createNavDots();
                this.setupObserver();
                this.setupKeyboard();
                this.setupCounters();
                this.updateProgress();
            }

            createNavDots() {
                this.slides.forEach((_, i) => {
                    const dot = document.createElement('button');
                    dot.style.cssText = 'width:10px;height:10px;border-radius:50%;border:2px solid var(--text-secondary);background:transparent;cursor:pointer;padding:0;transition:all 0.3s;';
                    dot.addEventListener('click', () => {
                        this.slides[i].scrollIntoView({ behavior: 'smooth' });
                    });
                    this.navDots.appendChild(dot);
                });
            }

            setupObserver() {
                const observer = new IntersectionObserver((entries) => {
                    entries.forEach(entry => {
                        if (entry.isIntersecting) {
                            entry.target.classList.add('visible');
                            const index = [...this.slides].indexOf(entry.target);
                            this.currentSlide = index;
                            this.updateProgress();
                            this.updateDots();
                            this.triggerCounters(entry.target);
                        }
                    });
                }, { threshold: 0.5 });

                this.slides.forEach(slide => observer.observe(slide));
            }

            setupKeyboard() {
                document.addEventListener('keydown', (e) => {
                    if (e.key === 'ArrowDown' || e.key === 'ArrowRight' || e.key === ' ') {
                        e.preventDefault();
                        const next = Math.min(this.currentSlide + 1, this.slides.length - 1);
                        this.slides[next].scrollIntoView({ behavior: 'smooth' });
                    }
                    if (e.key === 'ArrowUp' || e.key === 'ArrowLeft') {
                        e.preventDefault();
                        const prev = Math.max(this.currentSlide - 1, 0);
                        this.slides[prev].scrollIntoView({ behavior: 'smooth' });
                    }
                });
            }

            setupCounters() {
                this.countersTriggered = new Set();
            }

            triggerCounters(slide) {
                const counters = slide.querySelectorAll('.count-up');
                counters.forEach(counter => {
                    if (this.countersTriggered.has(counter)) return;
                    this.countersTriggered.add(counter);

                    const target = parseInt(counter.dataset.target);
                    const suffix = counter.dataset.suffix || '%';
                    const prefix = counter.dataset.prefix || '';
                    const duration = 1500;
                    const start = performance.now();

                    const animate = (now) => {
                        const elapsed = now - start;
                        const progress = Math.min(elapsed / duration, 1);
                        const eased = 1 - Math.pow(1 - progress, 3);
                        const current = Math.round(eased * target);
                        counter.textContent = prefix + current + suffix;
                        if (progress < 1) requestAnimationFrame(animate);
                    };
                    requestAnimationFrame(animate);
                });
            }

            updateProgress() {
                const progress = ((this.currentSlide + 1) / this.slides.length) * 100;
                this.progressBar.style.width = progress + '%';
            }

            updateDots() {
                const dots = this.navDots.children;
                [...dots].forEach((dot, i) => {
                    dot.style.background = i === this.currentSlide ? 'var(--accent)' : 'transparent';
                    dot.style.borderColor = i === this.currentSlide ? 'var(--accent)' : 'var(--text-secondary)';
                });
            }
        }

        new SlidePresentation();
    </script>
</body>
</html>
```

### Visual Hierarchy Checklist

Before delivering any presentation, verify:

- [ ] **Title slides** — Largest text on screen, nothing competes
- [ ] **Insight headlines** — State the takeaway, not the topic ("Revenue up 34%" not "Revenue Data")
- [ ] **One idea per slide** — If you're saying two things, make two slides
- [ ] **Metrics are huge** — The number itself should be the most visually dominant element
- [ ] **Supporting text is visually quiet** — Smaller, lighter, secondary color
- [ ] **Whitespace is intentional** — Empty space draws the eye to what's there
- [ ] **2-second test** — Can someone get the point in 2 seconds of looking?

---

## Phase 5: PPT Conversion

When converting PowerPoint files:

### Step 5.1: Extract Content

Use Python with `python-pptx` to extract all text, images, and notes:

```python
from pptx import Presentation
from pptx.util import Inches, Pt
import json, os

def extract_pptx(file_path, output_dir):
    prs = Presentation(file_path)
    slides_data = []
    assets_dir = os.path.join(output_dir, 'assets')
    os.makedirs(assets_dir, exist_ok=True)

    for slide_num, slide in enumerate(prs.slides):
        slide_data = {
            'number': slide_num + 1,
            'title': '',
            'content': [],
            'images': [],
            'notes': ''
        }

        for shape in slide.shapes:
            if shape.has_text_frame:
                if shape == slide.shapes.title:
                    slide_data['title'] = shape.text
                else:
                    slide_data['content'].append({
                        'type': 'text',
                        'content': shape.text
                    })

            if shape.shape_type == 13:  # Picture
                image = shape.image
                image_bytes = image.blob
                image_ext = image.ext
                image_name = f"slide{slide_num + 1}_img{len(slide_data['images']) + 1}.{image_ext}"
                image_path = os.path.join(assets_dir, image_name)
                with open(image_path, 'wb') as f:
                    f.write(image_bytes)
                slide_data['images'].append({
                    'path': f"assets/{image_name}",
                    'width': shape.width,
                    'height': shape.height
                })

        if slide.has_notes_slide:
            slide_data['notes'] = slide.notes_slide.notes_text_frame.text

        slides_data.append(slide_data)

    return slides_data
```

### Step 5.2: Confirm & Restructure

Present the extracted content. Ask if the user wants to:
1. Keep the original structure (just restyle)
2. Restructure using Phase 1 frameworks (recommended)
3. Keep structure but fix hierarchy issues

### Step 5.3: Style Selection

Proceed to Phase 3 (Style Discovery).

### Step 5.4: Generate HTML

Convert content into chosen style, preserving all images and text.

---

## Phase 6: Delivery

### Final Output

1. Clean up `.claude-design/slide-previews/` if it exists
2. Open the presentation: `open [filename].html`
3. Provide summary:

```
Your presentation is ready.

File: [filename].html
Style: [Style Name]
Slides: [count]
Structure: [Framework used]

Navigation:
- Arrow keys or Space to navigate
- Scroll/swipe works too
- Dots on the right to jump

To customize:
- Colors: :root CSS variables at the top
- Fonts: Change the font link
- Content: Each <section class="slide"> is one slide

Want me to adjust anything?
```

---

## Animation & Effect Reference

### Entrance Animations

```css
/* Fade + Slide Up (default) */
.reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s var(--ease-out-expo),
                transform 0.6s var(--ease-out-expo);
}

/* Scale In (for metrics) */
.reveal-scale {
    opacity: 0;
    transform: scale(0.9);
    transition: opacity 0.6s, transform 0.6s var(--ease-out-expo);
}

/* Blur In (dramatic) */
.reveal-blur {
    opacity: 0;
    filter: blur(10px);
    transition: opacity 0.8s, filter 0.8s var(--ease-out-expo);
}
```

### Background Effects

```css
/* Gradient Mesh (atmospheric) */
.gradient-bg {
    background:
        radial-gradient(ellipse at 20% 80%, rgba(120, 0, 255, 0.3) 0%, transparent 50%),
        radial-gradient(ellipse at 80% 20%, rgba(0, 255, 200, 0.2) 0%, transparent 50%),
        var(--bg-primary);
}

/* Grid Pattern (structured) */
.grid-bg {
    background-image:
        linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: 50px 50px;
}
```

### Tone → Animation Mapping

| Tone | Animation Style |
|------|-----------------|
| Authoritative | Subtle, fast (200-300ms). Minimal motion. Content speaks. |
| Bold | Larger transforms, neon glows, particle backgrounds. |
| Warm | Slow fades (800ms+), gentle scale. Nothing jarring. |
| Minimal | Opacity only. No transforms. Maximum simplicity. |

---

## Slide Type Templates

### Title Slide
- Hero-sized title
- One line of context (subtitle, date, author)
- Nothing else

### Insight Slide
- Headline IS the takeaway
- 2-3 supporting points max
- Visual hierarchy: headline > points > context

### Metric Slide
- One big number (animated counter)
- Context line (vs what? since when?)
- Optional comparison card

### Comparison Slide
- Before/After or Option A/Option B
- Grid layout, clear visual difference
- The "better" option has visual emphasis (border, color, size)

### Quote/Testimonial Slide
- Large pull quote
- Attribution below
- Minimal styling, let words breathe

### Closing/CTA Slide
- Clear ask or next step
- Contact/link information
- Mirror title slide aesthetic for bookend effect

---

## Troubleshooting

**Fonts not loading:** Check Fontshare/Google Fonts URL and CSS font-family names match.

**Animations not triggering:** Verify IntersectionObserver is running and `.visible` class is being added to slides.

**Scroll snap issues:** Ensure `scroll-snap-type: y mandatory` on html and `scroll-snap-align: start` on each `.slide`.

**Mobile issues:** Disable heavy effects at 768px. Test touch events. Reduce particle count.

**Performance:** Prefer `transform` and `opacity` for animations. Use `will-change` sparingly. Throttle scroll handlers.
