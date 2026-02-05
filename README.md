# BudStack Template Design Guide

**Purpose**: This repository contains the baseline structure, documentation, and guidelines for creating BudStack templates.

**For**: Claude AI Agent / Template Generator Skill

---

## Quick Start

When asked to create a new BudStack template, follow this process:

1. **Read this README** for overview
2. **Review TEMPLATE_BASELINE.md** for technical requirements
3. **Study reference templates** (healingbuds, wellness-nature, gta-cannabis)
4. **Generate new template** following the exact structure
5. **Validate** against checklist

---

## Repository Structure

```
template-design/
├── README.md                       # This file - start here
├── TEMPLATE_BASELINE.md            # Technical specification (MUST READ)
├── TEMPLATE_DESIGN_GUIDE.md        # Detailed design guide
├── DESIGNER_README.md              # Quick reference for designers
└── template.config.schema.json     # JSON schema for validation
```

---

## Template Philosophy

**Flexible but Simple**

Templates are the **storefront** - they handle the home page ONLY:
- Hero section with branding
- Feature/value proposition sections
- Product showcase (if applicable)
- Testimonials (optional)
- Call-to-action sections
- Custom navigation (optional)
- Custom footer (optional)

**Core pages are SaaS-managed:**
- Products page
- Consultation booking
- Contact page
- About page
- Research/education pages
- Compliance pages

**User control surface:**
- Logo upload
- Hero image upload
- Primary/secondary colors
- Font selection
- Business name, tagline
- Contact info (email, phone)

**Goal**: Customer can be **selling in 15 minutes** after selecting a template.

---

## Required Files for Every Template

```
template-name/
├── index.tsx                    # Main component (REQUIRED)
├── template.config.json         # Metadata (REQUIRED)
├── defaults.json                # Design system (REQUIRED)
├── styles.css                   # Stylesheet (REQUIRED)
├── components/                  # Components directory (REQUIRED)
│   ├── Hero.tsx                 # Hero section (REQUIRED)
│   ├── ConsultationCTA.tsx      # CTA component (REQUIRED)
│   ├── Navigation.tsx           # Custom nav (optional)
│   ├── Footer.tsx              # Custom footer (optional)
│   └── [Other sections]        # Variable components
└── README.md                    # Installation guide
```

---

## Critical Rules

### 1. HSL Colors ONLY

✅ **CORRECT:**
```json
"primaryColor": "178 48% 21%"
```

```css
--primary: 178 48% 21%;
--background: 0 0% 100%;
```

❌ **WRONG:**
```json
"primaryColor": "#1C4F4D"        /* No hex */
"primaryColor": "rgb(28,79,77)"  /* No RGB */
```

### 2. Platform Integration Variables

Every styles.css MUST include:

```css
.template-classname {
  --tenant-color-primary: hsl(var(--your-primary));
  --tenant-color-secondary: hsl(var(--your-secondary));
  --tenant-color-accent: hsl(var(--your-accent));
  --tenant-color-background: hsl(var(--background));
  --tenant-color-surface: hsl(var(--surface));
  --tenant-color-text: hsl(var(--foreground));
  --tenant-color-heading: hsl(var(--foreground));
  --tenant-color-border: hsl(var(--border));
  --tenant-color-primary-rgb: R, G, B;
  --tenant-color-secondary-rgb: R, G, B;

  --tenant-font-heading: 'Font', fallback;
  --tenant-font-base: 'Font', fallback;
}
```

### 3. Standardized Props

Every template index.tsx must accept:

```typescript
interface TemplateProps {
  tenant: Tenant;
  consultationUrl?: string;
  productsUrl?: string;
  contactUrl?: string;
  heroImageUrl?: string | null;
  logoUrl?: string | null;
  posts?: any[];
}
```

### 4. Component Requirements

**REQUIRED components:**
- Hero.tsx
- ConsultationCTA.tsx

**OPTIONAL components:**
- Navigation.tsx (if custom nav needed)
- Footer.tsx (if custom footer needed)
- Feature sections (variable based on design)

---

## Template Generation Workflow

### Step 1: Gather Requirements

When user requests a new template:
- **Template name/slug** (kebab-case)
- **Color palette** (primary, secondary, accent)
- **Font pairing** (heading + body)
- **Style direction** (modern, minimal, bold, retro, organic, etc.)
- **Hero images** (optional - can use placeholders)
- **Logo** (optional - can use placeholder)

### Step 2: Generate Design System

Create `defaults.json` with:
- Full HSL color palette (50-900 scales for primary colors)
- Typography scale (xs → 8xl)
- Font families with fallbacks
- Letter spacing definitions
- Custom shadows (theme-specific)
- Gradients (theme-specific)
- Value props (4 items)
- Navigation structure
- Footer structure
- Page content defaults

### Step 3: Create Stylesheet

Create `styles.css` with:
- Google Fonts import (if needed)
- Tailwind directives
- HSL color definitions in :root
- Platform integration variables (.template-classname)
- Utility class library
- Animations & keyframes
- Responsive breakpoints
- Component-specific styles

### Step 4: Build Components

Create components/:
- **Hero.tsx** - Hero section with image/video support
- **ConsultationCTA.tsx** - Call-to-action section
- **[Feature sections]** - Based on template design
- **Navigation.tsx** (if custom)
- **Footer.tsx** (if custom)

### Step 5: Create Main Component

Create `index.tsx`:
- Import all components
- Accept TemplateProps
- Render sections in logical order
- Use CSS variables for theming

### Step 6: Generate Metadata

Create `template.config.json`:
- Complete all required fields
- List all components
- Define customization options
- Set performance metrics
- Specify compatibility
- Document accessibility

### Step 7: Write README

Create `README.md`:
- Installation instructions
- Customization guide
- Component documentation
- Usage examples

---

## Reference Templates

### Healingbuds (Medical/Professional)
**Use as reference for:**
- Comprehensive design system
- Professional medical aesthetic
- Video hero support
- Extensive animations
- Full feature set

**Best for:** Premium medical cannabis brands wanting professional, trustworthy appearance

**Colors:** Sage-teal palette (HSL 178 48% 21%)
**Fonts:** Plus Jakarta Sans + Archivo Narrow
**Features:** Video hero, animations, extensive sections

### Wellness-Nature (Organic/Holistic)
**Use as reference for:**
- Earth-tone palettes
- Serif typography
- Organic aesthetics
- Spacious layouts

**Best for:** Wellness centers, natural health products, organic brands

**Colors:** Olive green palette (HSL 79 51% 52%)
**Fonts:** Lora (serif) + Montserrat (sans)
**Features:** Organic patterns, calm aesthetic, wellness-focused

### GTA-Cannabis (Retro/Bold)
**Use as reference for:**
- Vibrant color palettes
- Neon effects
- Comic-style shadows
- Urban aesthetics

**Best for:** Modern brands wanting street-style edge and bold presence

**Colors:** Coral, teal, yellow (HSL 0 58% 71%, 176 54% 56%, 48 100% 72%)
**Fonts:** Inter + Montserrat (modern sans-serif)
**Features:** Neon glows, comic shadows, retro gradients, bold typography

---

## Design System Patterns

### Color Palette Generation

For each primary brand color, generate a full scale:

```json
"brand-color": {
  "50": "HUE SAT% 97%",   // Lightest
  "100": "HUE SAT% 92%",
  "200": "HUE SAT% 82%",
  "300": "HUE SAT% 72%",
  "400": "HUE SAT% 62%",
  "500": "HUE SAT% 52%",  // Main color
  "600": "HUE SAT% 42%",
  "700": "HUE SAT% 32%",
  "800": "HUE SAT% 22%",
  "900": "HUE SAT% 14%"   // Darkest
}
```

Adjust saturation and lightness to create harmonious scales.

### Typography Scale

Always include complete scale:

```json
"fontSize": {
  "xs": "0.75rem",     // 12px
  "sm": "0.875rem",    // 14px
  "base": "1rem",      // 16px
  "lg": "1.125rem",    // 18px
  "xl": "1.25rem",     // 20px
  "2xl": "1.5rem",     // 24px
  "3xl": "1.875rem",   // 30px
  "4xl": "2.25rem",    // 36px
  "5xl": "3rem",       // 48px
  "6xl": "3.75rem",    // 60px
  "7xl": "4.5rem",     // 72px
  "8xl": "6rem"        // 96px
}
```

### Shadow Patterns

Theme-specific shadows:

```json
"shadows": {
  "theme-sm": "0 2px 8px rgba(R, G, B, 0.08)",
  "theme-md": "0 4px 16px rgba(R, G, B, 0.12)",
  "theme-lg": "0 8px 32px rgba(R, G, B, 0.16)",
  "theme-xl": "0 12px 48px rgba(R, G, B, 0.20)"
}
```

Use brand color in rgba format for thematic cohesion.

### Gradient Patterns

Always include:
- Primary gradient (brand color to darker/lighter)
- Hero overlay gradient (for hero sections)
- Card gradient (subtle, for hover effects)

---

## Validation Checklist

Before considering a template complete:

**File Structure:**
- [ ] index.tsx exists with proper structure
- [ ] template.config.json complete
- [ ] defaults.json with full design system
- [ ] styles.css with HSL colors
- [ ] components/Hero.tsx exists
- [ ] components/ConsultationCTA.tsx exists
- [ ] README.md with documentation

**Color Format:**
- [ ] All colors in HSL format (no hex, no rgb)
- [ ] Color scales (50-900) for primary colors
- [ ] --tenant-color-* variables defined in styles.css
- [ ] --tenant-font-* variables defined

**Design System:**
- [ ] Complete typography scale (xs-8xl)
- [ ] Letter spacing definitions
- [ ] Custom shadows (theme-specific)
- [ ] Gradient definitions
- [ ] Value props with 4 items
- [ ] Navigation structure
- [ ] Footer structure

**Components:**
- [ ] All components use TemplateProps correctly
- [ ] No hardcoded colors (CSS variables only)
- [ ] Responsive design (mobile-first)
- [ ] Accessibility (WCAG AA)

**Performance:**
- [ ] Lazy loading images
- [ ] Optimized animations
- [ ] Font display optimization
- [ ] Bundle size < 200KB gzip

---

## Common Patterns

### Hero Sections

**Image Hero:**
```tsx
<div className="relative h-screen">
  <Image
    src={heroImageUrl || '/default.jpg'}
    alt="Hero"
    fill
    className="object-cover"
  />
  <div className="absolute inset-0 bg-gradient-to-b from-black/60 to-black/80">
    <div className="container mx-auto h-full flex items-center">
      <div className="max-w-2xl">
        <h1>{businessName}</h1>
        <p>Tagline</p>
        <Button href={consultationUrl}>Get Started</Button>
      </div>
    </div>
  </div>
</div>
```

**Video Hero (if supported):**
```tsx
<div className="relative h-screen overflow-hidden">
  <video
    autoPlay
    muted
    loop
    playsInline
    className="absolute inset-0 w-full h-full object-cover"
  >
    <source src="/video.mp4" type="video/mp4" />
  </video>
  {/* Overlay content */}
</div>
```

### Value Props Section

```tsx
<section className="section-padding">
  <div className="container mx-auto">
    <h2>Why Choose Us</h2>
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
      {valueProps.map((prop) => (
        <div key={prop.title} className="card">
          <Icon name={prop.icon} />
          <h3>{prop.title}</h3>
          <p>{prop.description}</p>
        </div>
      ))}
    </div>
  </div>
</section>
```

### CTA Section

```tsx
<section className="section-padding bg-primary text-primary-foreground">
  <div className="container mx-auto text-center">
    <h2>Ready to Get Started?</h2>
    <p>Book your consultation today</p>
    <Button href={consultationUrl} size="lg">
      Book Consultation
    </Button>
  </div>
</section>
```

---

## Font Pairings

**Professional/Medical:**
- Plus Jakarta Sans + Archivo Narrow
- Inter + Roboto Slab
- Poppins + Merriweather

**Organic/Wellness:**
- Lora + Montserrat
- Crimson Text + Open Sans
- Playfair Display + Source Sans Pro

**Modern/Bold:**
- Inter + Montserrat
- Space Grotesk + Work Sans
- Archivo + Nunito Sans

**Elegant/Upscale:**
- Cormorant + Lato
- Cinzel + Raleway
- Bodoni Moda + Outfit

---

## Performance Best Practices

1. **Images:**
   - Use Next.js Image component
   - Provide width/height or fill
   - Use priority for above-fold images
   - Optimize file sizes (WebP format)

2. **Animations:**
   - Use CSS transforms (not top/left)
   - Prefer opacity and transform
   - Use will-change sparingly
   - Debounce scroll events

3. **Fonts:**
   - Use font-display: swap
   - Preload critical fonts
   - Subset fonts if possible
   - Limit font weights loaded

4. **Bundle:**
   - Code split heavy components
   - Lazy load below-fold content
   - Tree-shake unused utilities
   - Minimize dependencies

---

## Accessibility Requirements

**WCAG AA Minimum:**

1. **Color Contrast:**
   - Text: 4.5:1 minimum
   - Large text (18pt+): 3:1 minimum
   - UI components: 3:1 minimum

2. **Keyboard Navigation:**
   - All interactive elements focusable
   - Logical tab order
   - Visible focus indicators
   - Skip links for navigation

3. **Screen Readers:**
   - Semantic HTML (nav, main, section, article)
   - Alt text for images
   - ARIA labels where needed
   - Heading hierarchy (h1 → h6)

4. **Responsive:**
   - Text zoom to 200%
   - Mobile-friendly touch targets (44x44px)
   - No horizontal scrolling
   - Readable at all screen sizes

---

## Error Prevention

**Common Mistakes to Avoid:**

❌ Using hex colors instead of HSL
❌ Forgetting --tenant-color-* variables
❌ Hardcoding colors in components
❌ Missing TemplateProps interface
❌ Incomplete design system (missing scales)
❌ No letter spacing definitions
❌ Missing accessibility attributes
❌ Poor mobile responsiveness
❌ Too many font weights loaded
❌ Large bundle sizes (> 200KB)

✅ **Always:**
- Use HSL colors everywhere
- Define --tenant-color-* variables
- Use CSS variables in components
- Accept standardized TemplateProps
- Include complete design system
- Add letter spacing
- Test accessibility
- Test on mobile devices
- Optimize fonts
- Keep bundle size small

---

## Output Format

When generating a template, output each file separately:

**1. index.tsx**
```tsx
[Complete file content]
```

**2. template.config.json**
```json
{Complete file content}
```

**3. defaults.json**
```json
{Complete file content}
```

**4. styles.css**
```css
[Complete file content]
```

**5. components/Hero.tsx**
```tsx
[Complete file content]
```

**6. components/ConsultationCTA.tsx**
```tsx
[Complete file content]
```

**7. README.md**
```markdown
[Complete file content]
```

---

## Support

For questions or issues:
- GitHub: https://github.com/HealingBuds/budstack-templates
- Email: dev@healingbuds.com
- Docs: https://docs.budstack.com/templates

---

**Remember**: When in doubt, reference the **healingbuds template** as the gold standard. It represents the most complete and comprehensive implementation of the BudStack template system.
