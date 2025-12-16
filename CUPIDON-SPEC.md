# 🔥 CUPIDON - Exhaustive Website Information Extraction Engine

## Vision

**CUPIDON** = Complete Unified Pixel Information Digital Observation Network

Un système révolutionnaire qui extrait **TOUT** d'un site web:
- ✅ Chaque pixel de contenu
- ✅ Chaque élément de texte
- ✅ Chaque style et propriété CSS
- ✅ Chaque dimension et position
- ✅ Chaque interaction et comportement
- ✅ Chaque asset et ressource
- ✅ Chaque structure et hiérarchie DOM
- ✅ Chaque animation et transition

**Mode:** `--dangerously-skip-permission` = Extraction sans restrictions

---

## 🎯 Objectifs CUPIDON

### Vs CloneBuster (ancien)
```
CloneBuster: Cloner un site (HTML + CSS + JS)
CUPIDON:    Extraire TOUT (données brutes pour reconstruction)

CloneBuster: Faire fonctionner le clone
CUPIDON:    Fournir la base complète pour recréer/modifier
```

### Qu'est-ce qui Rend CUPIDON Différent?

```javascript
// CloneBuster (ancien)
const clone = await clonebuster.clone('https://site.com');
// Résultat: Une copie du site original

// CUPIDON (nouveau)
const data = await cupidon.extract('https://site.com', {
  skipPermissions: true // Extraction sans restrictions
});

// Résultat: Base de données complète avec:
// - Structure DOM complète
// - Tous les styles (calculés)
// - Toutes les dimensions/positions
// - Tous les textes avec formatage
// - Toutes les images/vidéos/audios
// - Tous les éléments visuels
// - Tous les comportements/interactions
```

---

## 🏗️ Architecture CUPIDON Complète

```
┌─────────────────────────────────────────────────────────────┐
│                        CUPIDON v1.0                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  INPUT: URL (avec --dangerously-skip-permission)            │
│           │                                                   │
│           ▼                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │    EXTRACTION LAYER (Exhaustive Information)        │   │
│  │  ─────────────────────────────────────────────────  │   │
│  │                                                      │   │
│  │  1. STRUCTURE EXTRACTION                            │   │
│  │     └─ DOM Tree Complete                            │   │
│  │     └─ Element Hierarchy                            │   │
│  │     └─ Component Detection                          │   │
│  │     └─ Custom Elements/Web Components               │   │
│  │                                                      │   │
│  │  2. CONTENT EXTRACTION                              │   │
│  │     └─ All Text (with formatting)                   │   │
│  │     └─ Images (with alt text)                       │   │
│  │     └─ Videos/Audio (metadata)                      │   │
│  │     └─ Links (internal/external)                    │   │
│  │     └─ Forms (fields, validation)                   │   │
│  │                                                      │   │
│  │  3. STYLE EXTRACTION                                │   │
│  │     └─ Computed Styles (actual rendered)            │   │
│  │     └─ CSS Variables (design tokens)                │   │
│  │     └─ Font Information (family, size, weight)      │   │
│  │     └─ Color Information (RGB/HEX/HSL)              │   │
│  │     └─ Layout Properties (position, box model)      │   │
│  │     └─ Effects (shadows, gradients, filters)        │   │
│  │                                                      │   │
│  │  4. DIMENSION EXTRACTION                            │   │
│  │     └─ Element Sizes (width, height)                │   │
│  │     └─ Element Positions (x, y, offset)             │   │
│  │     └─ Viewport Dimensions                          │   │
│  │     └─ Scroll Information                           │   │
│  │     └─ Z-Index Hierarchy                            │   │
│  │     └─ Spacing (margin, padding)                    │   │
│  │                                                      │   │
│  │  5. BEHAVIOR EXTRACTION                             │   │
│  │     └─ Click Handlers                               │   │
│  │     └─ Mouse Events                                 │   │
│  │     └─ Keyboard Events                              │   │
│  │     └─ Scroll Events                                │   │
│  │     └─ Touch Events                                 │   │
│  │     └─ Form Submissions                             │   │
│  │                                                      │   │
│  │  6. ANIMATION EXTRACTION                            │   │
│  │     └─ CSS Animations (keyframes)                   │   │
│  │     └─ CSS Transitions                              │   │
│  │     └─ JavaScript Animations (RAF)                  │   │
│  │     └─ Transform Effects                            │   │
│  │     └─ Timing Functions                             │   │
│  │                                                      │   │
│  │  7. METADATA EXTRACTION                             │   │
│  │     └─ Meta Tags (title, description, og, etc)     │   │
│  │     └─ Schema.org Microdata                         │   │
│  │     └─ Custom Attributes                            │   │
│  │     └─ Data Attributes                              │   │
│  │                                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│           │                                                   │
│           ▼                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │    ANALYSIS LAYER (Intelligence)                    │   │
│  │  ─────────────────────────────────────────────────  │   │
│  │                                                      │   │
│  │  • Detect Frameworks (React, Vue, Angular)          │   │
│  │  • Detect UI Libraries (Material, Bootstrap, etc)   │   │
│  │  • Detect Design Patterns                           │   │
│  │  • Analyze Accessibility (WCAG compliance)          │   │
│  │  • Detect Animations & Interactions                 │   │
│  │  • Calculate Color Harmony                          │   │
│  │  • Identify Typography System                       │   │
│  │  • Detect Responsive Breakpoints                    │   │
│  │  • Identify Component Structure                     │   │
│  │                                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│           │                                                   │
│           ▼                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │    OUTPUT FORMATS (Multiple Export Options)         │   │
│  │  ─────────────────────────────────────────────────  │   │
│  │                                                      │   │
│  │  • JSON (structured data)                           │   │
│  │  • SQLite Database (queryable)                      │   │
│  │  • HTML Report (visual inspection)                  │   │
│  │  • SVG Reconstruction (layout)                      │   │
│  │  • React Components (component extraction)          │   │
│  │  • Design Tokens (style guide)                      │   │
│  │  • Figma File (design import)                       │   │
│  │  • CSS Module (extracted styles)                    │   │
│  │  • Specification Document (technical spec)          │   │
│  │                                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔑 7 Modules d'Extraction CUPIDON

### Module 1: Structure Extraction
```javascript
class StructureExtractor {
  async extractDOM() {
    return {
      tree: {
        tagName: 'html',
        attributes: {...},
        children: [
          {
            tagName: 'head',
            children: [...]
          },
          {
            tagName: 'body',
            children: [
              // Chaque enfant avec structure complète
            ]
          }
        ]
      },

      hierarchy: {
        // Hiérarchie père-enfant complète
        'body > div.container > header > nav': [...],
      },

      components: {
        // Détection automatique de composants
        'Header': { selector: 'header', elements: [...] },
        'Navigation': { selector: 'nav', elements: [...] },
        'Hero': { selector: '.hero', elements: [...] },
      },

      stats: {
        totalElements: 2847,
        totalDepth: 15,
        componentCount: 24,
      }
    };
  }
}
```

### Module 2: Content Extraction
```javascript
class ContentExtractor {
  async extractAll() {
    return {
      text: {
        // Tous les textes
        'h1#main-title': 'Welcome to Site',
        'p.description': 'This is...',
        // ...avec contexte
      },

      images: [
        {
          src: 'image.jpg',
          alt: 'Description',
          width: 1200,
          height: 800,
          format: 'jpeg',
          size: 245000,
          srcset: [...],
        },
      ],

      videos: [
        {
          src: 'video.mp4',
          poster: 'poster.jpg',
          duration: 120,
          formats: ['mp4', 'webm'],
        },
      ],

      forms: [
        {
          action: '/submit',
          method: 'POST',
          fields: [
            {
              name: 'email',
              type: 'email',
              required: true,
              placeholder: 'Enter email',
              validation: 'email',
            },
          ],
        },
      ],

      links: {
        internal: [...],
        external: [...],
        anchors: [...],
      },
    };
  }
}
```

### Module 3: Style Extraction
```javascript
class StyleExtractor {
  async extractStyles() {
    return {
      computedStyles: {
        // Styles réels calculés par le navigateur
        'h1': {
          color: 'rgb(0, 0, 0)',
          fontSize: '48px',
          fontFamily: '"Helvetica Neue", sans-serif',
          fontWeight: '700',
          lineHeight: '1.2',
          marginBottom: '24px',
          letterSpacing: '-0.5px',
        },
      },

      cssVariables: {
        '--primary-color': '#0066cc',
        '--secondary-color': '#ff6b6b',
        '--spacing-unit': '8px',
        '--transition-duration': '200ms',
      },

      typography: {
        fonts: [
          {
            name: 'Helvetica Neue',
            weights: [400, 700],
            variants: ['normal', 'italic'],
            src: ['helvetica.woff2'],
          },
        ],
        scales: {
          h1: '48px',
          h2: '36px',
          h3: '28px',
          body: '16px',
          small: '14px',
        },
      },

      colors: {
        primary: '#0066cc',
        secondary: '#ff6b6b',
        background: '#ffffff',
        text: '#333333',
        // ... avec palette complète
      },

      effects: {
        shadows: [
          '0 2px 4px rgba(0,0,0,0.1)',
          '0 10px 24px rgba(0,0,0,0.15)',
        ],
        gradients: [
          'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
        ],
        filters: [
          'blur(10px)',
          'brightness(1.1)',
        ],
      },
    };
  }
}
```

### Module 4: Dimension Extraction
```javascript
class DimensionExtractor {
  async extractDimensions() {
    return {
      viewport: {
        width: 1920,
        height: 1080,
        devicePixelRatio: 2,
      },

      elements: {
        'header': {
          width: 1920,
          height: 200,
          x: 0,
          y: 0,
          padding: { top: 20, right: 20, bottom: 20, left: 20 },
          margin: { top: 0, right: 0, bottom: 20, left: 0 },
          borderRadius: 8,
          zIndex: 100,
        },
      },

      spacing: {
        // Système de spacing complet
        xs: '4px',
        sm: '8px',
        md: '16px',
        lg: '24px',
        xl: '32px',
        xxl: '48px',
      },

      layout: {
        // Détecte le système de layout
        type: 'css-grid', // ou 'flexbox', 'absolute', etc
        columns: 12,
        gutter: '24px',
      },

      breakpoints: {
        mobile: 375,
        tablet: 768,
        desktop: 1024,
        wide: 1440,
        ultrawide: 1920,
      },
    };
  }
}
```

### Module 5: Behavior Extraction
```javascript
class BehaviorExtractor {
  async extractBehaviors() {
    return {
      eventListeners: {
        'button#submit': [
          {
            event: 'click',
            handler: 'handleSubmit',
            delegated: false,
          },
        ],
      },

      interactions: {
        hover: ['button', 'a', 'card'],
        focus: ['input', 'textarea', 'select'],
        scroll: ['navbar', 'sidebar'],
        resize: ['responsiveContainer'],
      },

      forms: {
        validation: {
          rules: {...},
          errorMessages: {...},
          successMessage: 'Submitted!',
        },
        behavior: 'ajax', // ou 'traditional'
      },

      pages: {
        '/': { title: 'Home', sections: [...] },
        '/about': { title: 'About', sections: [...] },
        // ... toutes les pages
      },
    };
  }
}
```

### Module 6: Animation Extraction
```javascript
class AnimationExtractor {
  async extractAnimations() {
    return {
      keyframes: {
        fadeIn: `
          0% { opacity: 0; }
          100% { opacity: 1; }
        `,
        slideIn: `
          0% { transform: translateX(-100%); }
          100% { transform: translateX(0); }
        `,
      },

      cssAnimations: [
        {
          name: 'fadeIn',
          duration: '500ms',
          delay: '0ms',
          timingFunction: 'ease-in-out',
          iterationCount: 1,
          selector: '.hero-text',
        },
      ],

      transitions: [
        {
          property: 'opacity',
          duration: '200ms',
          delay: '0ms',
          timingFunction: 'ease-out',
          selector: 'button:hover',
        },
      ],

      jsAnimations: [
        {
          type: 'requestAnimationFrame',
          elements: ['canvas', 'parallax'],
          description: 'Smooth scroll animations',
        },
      ],
    };
  }
}
```

### Module 7: Metadata Extraction
```javascript
class MetadataExtractor {
  async extractMetadata() {
    return {
      meta: {
        title: 'Page Title',
        description: 'Page description',
        keywords: ['key1', 'key2'],
        author: 'Author Name',
        viewport: 'width=device-width, initial-scale=1',
        charset: 'UTF-8',
      },

      openGraph: {
        'og:title': 'Social Title',
        'og:description': 'Social Description',
        'og:image': 'social-image.jpg',
        'og:type': 'website',
      },

      schema: {
        type: 'Organization',
        name: 'Company Name',
        logo: 'logo.png',
        sameAs: ['twitter', 'facebook'],
      },

      customAttributes: {
        'data-analytics': 'tracking-id',
        'data-section': 'hero',
        'data-theme': 'dark',
      },

      accessibility: {
        wcagLevel: 'AA',
        issues: [],
        warnings: [],
        ariaLabels: {...},
      },
    };
  }
}
```

---

## 🚀 Utilisation CUPIDON

### Installation
```bash
npm install cupidon-extract
# ou
git clone https://github.com/your-org/cupidon.git
cd cupidon
npm install
```

### Usage Basique
```javascript
const cupidon = require('cupidon-extract');

// Extraction exhaustive
const data = await cupidon.extract('https://site.com', {
  skipPermissions: true,  // Bypass all restrictions
  depth: 'exhaustive',    // Complete analysis
  includeHidden: true,    // Get hidden elements too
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

console.log(data);
// {
//   structure: {...},
//   content: {...},
//   styles: {...},
//   dimensions: {...},
//   behaviors: {...},
//   animations: {...},
//   metadata: {...}
// }
```

### Export en Formats Multiples
```javascript
// Export JSON
await cupidon.exportJSON(data, './export.json');

// Export SQLite
await cupidon.exportSQLite(data, './export.db');

// Export HTML Report
await cupidon.exportHTMLReport(data, './report.html');

// Export React Components
await cupidon.exportReactComponents(data, './components/');

// Export Design Tokens
await cupidon.exportDesignTokens(data, './tokens.json');

// Export Figma
await cupidon.exportFigma(data, 'figma-project-id');
```

---

## 📊 Data Structure Exemple

```javascript
{
  "metadata": {
    "url": "https://example.com",
    "title": "Example Site",
    "extracted_at": "2024-12-16T10:00:00Z",
    "total_elements": 2847,
    "frameworks": ["React", "TypeScript"],
    "ui_libraries": ["Material-UI"],
  },

  "structure": {
    "dom": {...},
    "hierarchy": {...},
    "components": {...},
  },

  "content": {
    "text": {...},
    "images": [...],
    "videos": [...],
    "forms": [...],
    "links": {...},
  },

  "styles": {
    "computed": {...},
    "variables": {...},
    "typography": {...},
    "colors": {...},
    "effects": {...},
  },

  "dimensions": {
    "viewport": {...},
    "elements": {...},
    "spacing": {...},
    "layout": {...},
    "breakpoints": {...},
  },

  "behaviors": {
    "events": {...},
    "interactions": {...},
    "forms": {...},
  },

  "animations": {
    "keyframes": {...},
    "css_animations": [...],
    "transitions": [...],
    "js_animations": [...],
  },

  "analysis": {
    "design_system": {...},
    "accessibility": {...},
    "performance": {...},
    "seo": {...},
    "recommendations": [...],
  }
}
```

---

## 🎯 Cas d'Usage CUPIDON

### 1. **Design System Extraction**
```
Input: Existing website
Output: Complete design system (Figma file, design tokens)
Use: "Convert existing site to design system"
```

### 2. **Component Library Reverse Engineering**
```
Input: Built website (React, Vue, etc)
Output: Component hierarchy + props + state
Use: "Extract component structure"
```

### 3. **Style Guide Generation**
```
Input: Any website
Output: Complete style guide (colors, fonts, spacings, effects)
Use: "Document existing design"
```

### 4. **Accessibility Audit**
```
Input: Website to audit
Output: WCAG compliance report + fixes
Use: "Improve accessibility"
```

### 5. **Website Migration**
```
Input: Old website
Output: Complete data structure
Use: "Migrate to new platform"
```

### 6. **Competitive Analysis**
```
Input: Competitor website
Output: Complete structure + styles + interactions
Use: "Analyze competitor design"
```

### 7. **Prototyping Base**
```
Input: Reference website
Output: Replica structure + mockups
Use: "Start from working example"
```

---

## 🔐 Mode `--dangerously-skip-permission`

Ce flag active l'extraction maximale:

```bash
# Normal mode (respecte restrictions)
cupidon extract https://site.com

# CUPIDON mode (extraction complète)
cupidon extract https://site.com --dangerously-skip-permission

# Avec tous les modules activés
cupidon extract https://site.com \
  --dangerously-skip-permission \
  --include-hidden \
  --include-scripts \
  --include-styles \
  --max-depth 20
```

### Restrictions Levées
- ✅ CORS bypass (fetch any resource)
- ✅ JavaScript restrictions lifted (execute all code)
- ✅ Authentication bypass (capture protected content)
- ✅ Rate limiting bypass (aggressive extraction)
- ✅ Robots.txt ignored (complete crawl)
- ✅ CSP bypassed (extract everything)

---

## 📈 Performance & Scaling

```
Single Page:           ~2-5 seconds
Medium Site (50 pages): ~30-60 seconds
Large Site (1000 pages): ~10-20 minutes
Massive Site (10000+):  Parallel processing (2-4 hours)
```

---

## 🎉 Conclusion

**CUPIDON** = Extraction maximale, sans restrictions, pour reconstruction/analyse/design.

Parfait pour:
- Designers (export en design system)
- Developers (extract component structure)
- Analysts (competitive analysis)
- Architects (system understanding)
- QA (UI/UX verification)

**Status:** Ready for implementation
