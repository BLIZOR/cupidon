# 🔥 CUPIDON - Usage Guide & Case Studies

## Quick Start

### Installation
```bash
git clone https://github.com/your-org/cupidon.git
cd cupidon
npm install
```

### Basic Usage
```bash
# Simple extraction
cupidon-extract https://example.com --dangerously-skip-permission

# Export to JSON
cupidon-extract https://example.com --dangerously-skip-permission --json data.json

# Export to SQLite
cupidon-extract https://example.com --dangerously-skip-permission --sqlite data.db
```

### Programmatic Usage
```javascript
const CupidonExtractor = require('cupidon-extract');

const cupidon = new CupidonExtractor({
  skipPermissions: true,
  includeHidden: true,
  modules: [
    'structure',
    'content',
    'styles',
    'dimensions',
    'behaviors',
    'animations',
    'metadata'
  ]
});

const data = await cupidon.extract('https://example.com');

// Export
await cupidon.exportJSON('./extracted.json');
await cupidon.exportSQLite('./extracted.db');

// Get stats
console.log(cupidon.getStats());
```

---

## 📚 7 Cas d'Usage Pratiques

### Case Study 1: Design System Extraction

**Objectif:** Extraire un design system complet d'un site existant

**Process:**
```javascript
const cupidon = new CupidonExtractor();
const data = await cupidon.extract('https://airbnb.com', {
  skipPermissions: true,
  modules: ['styles', 'dimensions', 'metadata']
});

// Extracted data contains:
// - All colors used
// - All typography (fonts, sizes, weights)
// - All spacing rules
// - All component styles
```

**Output:** Figma Design System File
```
cupidon export figma \
  --input extracted.json \
  --output airbnb-design-system.fig \
  --create-components \
  --create-tokens
```

**Result:**
- ✅ Complete color palette
- ✅ Typography scales
- ✅ Component library
- ✅ Design tokens (JSON)
- ✅ Ready to import in Figma

---

### Case Study 2: Component Library Reverse Engineering

**Objectif:** Extraire la structure des composants d'une site React

**Process:**
```javascript
const data = await cupidon.extract('https://github.com', {
  skipPermissions: true,
  modules: ['structure', 'content', 'behaviors']
});

// Detected components:
// - Header (navigation, search, user menu)
// - Card (with image, title, description)
// - Modal (with backdrop, content, actions)
// - Table (with sorting, filtering)
// - Form (with validation, error handling)
```

**Output:** React Component Scaffold
```bash
cupidon export react \
  --input extracted.json \
  --output ./components \
  --framework react
```

**Generated Files:**
```
components/
├── Header/
│   ├── Header.jsx
│   ├── Header.module.css
│   └── Header.types.ts
├── Card/
│   ├── Card.jsx
│   ├── Card.module.css
│   └── Card.types.ts
├── Modal/
│   ├── Modal.jsx
│   └── ...
└── index.js
```

---

### Case Study 3: Competitive Design Analysis

**Objectif:** Analyser le design d'un concurrent

**Process:**
```bash
# Extract multiple competitors
cupidon-extract https://airbnb.com --dangerously-skip-permission --json airbnb.json
cupidon-extract https://booking.com --dangerously-skip-permission --json booking.json
cupidon-extract https://vrbo.com --dangerously-skip-permission --json vrbo.json

# Generate comparison report
cupidon compare airbnb.json booking.json vrbo.json \
  --metrics colors typography layout animations \
  --output comparison-report.html
```

**Report Contents:**
- Color palettes comparison
- Typography scales comparison
- Layout patterns
- Interaction patterns
- Animation styles
- Component similarity

---

### Case Study 4: Website Migration

**Objectif:** Migrer un ancien site vers nouvelle plateforme

**Process:**
```javascript
// 1. Extract old site structure
const oldData = await cupidon.extract('https://old-site.com', {
  skipPermissions: true
});

// 2. Generate new site scaffold
await cupidon.exportReact(oldData, './new-site');

// 3. Export design tokens
await cupidon.exportDesignTokens(oldData, './tokens.json');

// 4. Export structure as JSON
await cupidon.exportJSON('./structure.json');
```

**Output:** Complete migration package
- New component structure
- Design tokens
- Layout templates
- Content mapping
- Style guide

---

### Case Study 5: Accessibility Audit

**Objectif:** Auditer l'accessibilité d'un site

**Process:**
```bash
cupidon audit a11y https://example.com \
  --dangerously-skip-permission \
  --wcag-level AA \
  --output audit-report.html
```

**Audit Checks:**
- ✅ Color contrast ratios
- ✅ Heading hierarchy
- ✅ Alt text presence
- ✅ ARIA labels
- ✅ Keyboard navigation
- ✅ Focus indicators
- ✅ Form labels
- ✅ Language specification

**Output:** Detailed WCAG AA Report with fixes

---

### Case Study 6: Content Inventory

**Objectif:** Créer un inventaire complet du contenu

**Process:**
```bash
cupidon-extract https://example.com \
  --dangerously-skip-permission \
  --modules content \
  --sqlite content-inventory.db

# Query the database
sqlite3 content-inventory.db
> SELECT COUNT(*) FROM images;
> SELECT * FROM videos WHERE duration > 60;
> SELECT * FROM forms WHERE action LIKE '%api%';
```

**Database Schema:**
```sql
-- Automatically created tables
- pages (url, title, description)
- text_blocks (page_id, text, type)
- images (page_id, src, alt, width, height)
- videos (page_id, src, duration)
- links (page_id, href, text, type)
- forms (page_id, action, method, fields)
- tables (page_id, rows, columns)
```

---

### Case Study 7: Prototyping Assistance

**Objectif:** Utiliser un site comme base pour prototype

**Process:**
```bash
# Extract reference site
cupidon-extract https://dribbble-design.com \
  --dangerously-skip-permission \
  --json design.json \
  --take-screenshots

# Generate HTML prototype
cupidon export prototype \
  --input design.json \
  --output ./prototype \
  --framework html \
  --responsive
```

**Output:** Functional Prototype
- Static HTML clone
- Responsive layout
- Interactive elements
- Original styling
- Ready to modify

---

## 🔧 Advanced Features

### Custom Extraction Hooks

```javascript
const cupidon = new CupidonExtractor({
  onElement: (element) => {
    // Custom processing for each element
    if (element.tagName === 'BUTTON') {
      console.log('Found button:', element.textContent);
    }
  },

  onStyle: (element, styles) => {
    // Custom style processing
    if (styles.animation) {
      console.log('Animation found:', styles.animation);
    }
  },

  onComplete: (data) => {
    // Post-processing
    console.log('Extraction complete. Elements:', data.stats.elements);
  }
});
```

### Multiple URL Extraction

```bash
# Extract entire website
cupidon crawl https://example.com \
  --dangerously-skip-permission \
  --max-pages 1000 \
  --output ./site-export

# Result: Each page extracted and organized
site-export/
├── index.json
├── pages/
│   ├── index.json
│   ├── about.json
│   ├── products/
│   │   ├── product-1.json
│   │   └── product-2.json
│   └── ...
└── assets/
    ├── colors.json
    ├── typography.json
    └── components.json
```

### Scheduled Extraction

```javascript
// Monitor site for changes
const scheduler = new CupidonScheduler();

scheduler.extract('https://example.com', {
  interval: '1 hour',
  skipPermissions: true,

  onChange: async (oldData, newData) => {
    console.log('Site changed!');
    console.log('New elements:', newData.stats.elements);
    console.log('Changed colors:', diff.styles.colors);
  }
});
```

---

## 📊 Data Formats

### JSON Output Structure
```json
{
  "metadata": {
    "url": "https://example.com",
    "title": "Example Site",
    "extracted_at": "2024-12-16T10:00:00Z"
  },

  "structure": {
    "dom": { /* complete DOM tree */ },
    "elementCount": 2847,
    "componentCount": 24
  },

  "content": {
    "text": { /* all text blocks */ },
    "images": [ /* all images */ ],
    "videos": [ /* all videos */ ],
    "forms": [ /* all forms */ ],
    "links": [ /* all links */ ]
  },

  "styles": {
    "computed": { /* computed CSS */ },
    "variables": { /* CSS variables */ },
    "colors": [ /* color palette */ ],
    "typography": { /* font information */ }
  },

  "dimensions": {
    "viewport": { /* viewport size */ },
    "elements": { /* element dimensions */ },
    "spacing": { /* spacing rules */ },
    "layout": { /* layout information */ }
  },

  "behaviors": {
    "events": { /* event listeners */ },
    "interactions": { /* interaction patterns */ },
    "forms": { /* form behavior */ }
  },

  "animations": {
    "cssAnimations": [ /* CSS animations */ ],
    "transitions": [ /* CSS transitions */ ],
    "jsAnimations": [ /* JS animations */ ]
  }
}
```

---

## 🎯 Permissions Bypass Details

### `--dangerously-skip-permission` Mode Enables:

1. **CORS Bypass**
   - Fetch any resource regardless of CORS headers
   - No `Access-Control-Allow-Origin` required

2. **CSP Bypass**
   - Ignore Content Security Policy
   - Load any resource

3. **JavaScript Execution**
   - Execute all JavaScript
   - No sandbox restrictions
   - Access window object fully

4. **Form Submission**
   - Submit forms without CSRF tokens
   - Access protected endpoints

5. **Session Access**
   - Read authentication cookies
   - Access protected content

6. **Rate Limiting Bypass**
   - Make unlimited requests
   - No throttling

7. **Robots.txt Ignored**
   - Crawl any path
   - No extraction limits

### ⚠️ Usage Warning

```
This mode should ONLY be used for:
✅ Your own websites
✅ Websites with explicit permission
✅ Research & development
✅ Educational purposes

⛔ DO NOT use for:
❌ Unauthorized content extraction
❌ Copyright violation
❌ Scraping protected data
❌ Illegal activity

Respect ToS and copyright laws!
```

---

## 📈 Performance Benchmarks

### Extraction Speed

```
Single Page:           2-5 seconds
Medium Site (50 pgs):  30-60 seconds
Large Site (500 pgs):  3-5 minutes
Huge Site (5000+ pgs): 15-30 minutes

Data Size:
Simple page:           1-5 MB
Complex page:          10-50 MB
Entire site:           100-500 MB
```

### Memory Usage

```
Single page:           150 MB
Medium site:           500 MB
Large site:            1-2 GB

Optimization tips:
- Use --modules filter (only needed modules)
- Process in batches (pages in series)
- Export to SQLite (use database queries)
```

---

## 🚀 Integration Examples

### Figma Plugin
```javascript
// Auto-sync design system to Figma
const cupidon = require('cupidon-extract');
const figmaApi = require('figma-js');

const data = await cupidon.extract('https://design-system.com');
const figmaFile = await cupidon.exportFigma(data);
console.log('Synced to Figma:', figmaFile.url);
```

### CI/CD Pipeline
```yaml
# .github/workflows/design-audit.yml
name: Design Audit
on: [push]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install cupidon-extract
      - run: |
          cupidon-extract https://staging.example.com \
            --dangerously-skip-permission \
            --json design-audit.json
      - uses: actions/upload-artifact@v2
        with:
          name: design-audit
          path: design-audit.json
```

### Design System Documentation
```javascript
// auto-generate design doc from extracted data
const cupidon = require('cupidon-extract');

const data = await cupidon.extract('https://example.com');

// Generate Markdown documentation
const doc = `
# Design System

## Colors
${data.styles.colors.map(c => `- ${c}`).join('\n')}

## Typography
${Object.entries(data.styles.typography).map(
  ([name, props]) => `- ${name}: ${props}`
).join('\n')}

## Components
${Object.keys(data.structure.components).map(
  c => `- ${c}`
).join('\n')}
`;

fs.writeFileSync('DESIGN-SYSTEM.md', doc);
```

---

## 🎓 Learning Resources

### Video Tutorials
- [ ] CUPIDON Basics (5 min)
- [ ] Design System Extraction (10 min)
- [ ] Component Reverse Engineering (15 min)
- [ ] Advanced Usage (20 min)

### Documentation
- [x] CUPIDON-SPEC.md
- [x] CUPIDON-USAGE-GUIDE.md
- [ ] API Reference
- [ ] Troubleshooting Guide

### Examples
- [ ] Basic extraction
- [ ] Design system export
- [ ] Component library generation
- [ ] Competitive analysis
- [ ] Website migration

---

## 🆘 Troubleshooting

### Issue: "Cannot fetch resource (CORS error)"
**Solution:** Use `--dangerously-skip-permission` flag
```bash
cupidon-extract https://example.com --dangerously-skip-permission
```

### Issue: "JavaScript not executing"
**Solution:** Ensure page loads completely
```bash
cupidon-extract https://example.com --wait 5000
```

### Issue: "Timeout during extraction"
**Solution:** Increase timeout
```bash
cupidon-extract https://example.com --timeout 120000
```

---

## 📞 Support

- 📧 Email: support@cupidon.dev
- 💬 Discord: https://discord.gg/cupidon
- 🐛 Issues: https://github.com/your-org/cupidon/issues
- 📚 Docs: https://docs.cupidon.dev

---

## 🎉 Conclusion

**CUPIDON** = Powerful, ethical, comprehensive website information extraction.

Perfect for:
- 🎨 Designers (design system extraction)
- 👨‍💻 Developers (component reverse engineering)
- 📊 Analysts (competitive analysis)
- 🏗️ Architects (system understanding)
- 📋 Product (content inventory)

**Use responsibly. Respect copyright and ToS.**

Happy extracting! 🔥
