<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="./assets/logos/primary/zete-reverse.svg">
  <source
    media="(prefers-color-scheme: light)"
    srcset="./assets/logos/primary/zete-primary.svg">
  <img
    alt="ZETE"
    src="./assets/logos/primary/zete-primary.svg"
    width="220">
</picture>

# ZETE — Brand System

**Building technology to solve real-world problems.**

Official repository for ZETE's institutional brand identity, visual assets, communication guidelines and design tokens.

## About ZETE

ZETE is a technology company born in Recife, Brazil.

We combine engineering, science and creativity to develop meaningful products, address real-world challenges and create new possibilities through technology.

Our identity is intentionally independent of any specific industry, market or technological domain.

## Brand system

The ZETE Brand System establishes the visual and communication foundations of the company.

It is designed to ensure consistency across institutional websites, digital platforms, presentations, publications, commercial materials and future applications.

### Brand principles

- Simplicity
- Curiosity
- Technical excellence
- Creativity
- Integrity
- Responsibility
- Purposeful innovation

## Visual identity

The ZETE visual identity is composed of three fundamental elements:

| Element      | Description                                           |
| ------------ | ----------------------------------------------------- |
| Primary Logo | Complete institutional signature                      |
| Brand Symbol | Independent Z letterform for compact applications     |
| Graphic Mark | Complementary graphic element for visual compositions |

Official assets are available in SVG and PNG formats.

SVG is the preferred master format, while PNG is provided for general-purpose applications.

### Color palette

| Color            | HEX       | Role      |
| ---------------- | --------- | --------- |
| ZETE Charcoal    | `#363636` | Primary   |
| ZETE Graphite    | `#5D5D5D` | Secondary |
| ZETE Gray        | `#A0A0A0` | Secondary |
| ZETE Deep Forest | `#3E5945` | Accent    |
| ZETE Off White   | `#F5F5F5` | Neutral   |
| ZETE White       | `#FFFFFF` | Neutral   |

The institutional identity is predominantly grayscale, complemented by Deep Forest as an accent color.

### Typography

Manrope is the exclusive institutional typeface of ZETE.

- Typeface: Manrope
- Classification: Geometric Sans Serif
- Font weights: 200–800
- License: SIL Open Font License 1.1
- Source: [Google Fonts — Manrope](https://fonts.google.com/specimen/Manrope)

The official ZETE logo is a custom wordmark and must not be recreated using Manrope or any other typeface.

## Brand guidelines

The following documents establish the official principles and specifications of the ZETE brand system.

| Document                                                        | Description                                                |
| --------------------------------------------------------------- | ---------------------------------------------------------- |
| [Brand Foundation](guidelines/brand.md)                         | History, purpose, mission, vision, values and positioning  |
| [Color Guidelines](guidelines/colors.md)                        | Institutional palette and color applications               |
| [Typography Guidelines](guidelines/typography.md)               | Typeface, hierarchy, weights and typography specifications |
| [Logo Usage](guidelines/logo-usage.md)                          | Logo variations, clear space and application rules         |
| [Graphic Language](guidelines/graphic-language.md)              | Visual elements, composition, patterns and motion          |
| [Voice and Tone](guidelines/voice-and-tone.md)                  | Institutional personality and communication standards      |
| [Brand Architecture and Co-branding](guidelines/co-branding.md) | Corporate and product brand relationships                  |

## Brand assets

Official visual assets are organized according to their intended applications.

| Directory                                    | Contents                            |
| -------------------------------------------- | ----------------------------------- |
| [Primary logos](assets/logos/primary/)       | Primary and reverse logo variations |
| [Monochrome logos](assets/logos/monochrome/) | Single-color logo variations        |
| [Brand symbols](assets/logos/symbol/)        | Independent Z symbol variations     |
| [Graphic elements](assets/graphics/)         | Complementary graphic marks         |

Only approved assets should be used in institutional communication.

## Design tokens

The brand system provides reusable design tokens for digital applications.

| File                                      | Description                                |
| ----------------------------------------- | ------------------------------------------ |
| [colors.json](tokens/colors.json)         | Structured institutional color definitions |
| [typography.json](tokens/typography.json) | Structured typography definitions          |
| [brand.css](tokens/brand.css)             | CSS variables and semantic design tokens   |

The CSS design tokens include:

- Institutional color palette
- Font family and weights
- Typography scale
- Line heights
- Letter spacing
- Semantic color definitions
- Light and dark theme foundations

Design tokens should remain consistent with the official brand guidelines.

## Brand architecture

ZETE adopts an endorsed product brand architecture.

Products developed by ZETE may maintain independent names, visual identities, color palettes, typography systems, communication strategies and market positioning.

### SOFI

SOFI is the first technology product developed by ZETE.

It is a football financial intelligence platform that combines software engineering, automation and data intelligence to make economic and financial information more accessible, structured and meaningful.

SOFI maintains an independent product identity while establishing its institutional relationship with ZETE.

Product brand repository: [wearezete/sofi-brand](https://github.com/wearezete/sofi-brand).

## Repository structure

```
zete-brand/
├── README.md
├── LICENSE-NOTE.md
├── CHANGELOG.md
│
├── assets/
│   ├── logos/
│   │   ├── primary/
│   │   ├── monochrome/
│   │   └── symbol/
│   └── graphics/
│
├── guidelines/
│   ├── brand.md
│   ├── colors.md
│   ├── typography.md
│   ├── logo-usage.md
│   ├── graphic-language.md
│   ├── voice-and-tone.md
│   └── co-branding.md
│
└── tokens/
    ├── colors.json
    ├── typography.json
    └── brand.css
```

## Brand governance

This repository serves as the institutional source of truth for the ZETE brand system.

Changes to the institutional identity, visual assets, design tokens or communication guidelines must be documented and reviewed before publication.

Product-specific identities are maintained independently in their respective brand repositories.

## Versioning

The ZETE Brand System follows a versioning convention inspired by Semantic Versioning:

- Major — Significant changes to the identity or brand system.
- Minor — New approved assets, guidelines or compatible extensions.
- Patch — Documentation corrections and technical adjustments.

See the [CHANGELOG](CHANGELOG.md) for the complete version history.

Official versions are available through [GitHub Releases](https://github.com/wearezete/zete-brand/releases).

## Usage and intellectual property

Public access to this repository does not imply unrestricted permission to use, reproduce, modify or redistribute ZETE brand assets.

See the [Brand Asset Usage Notice](LICENSE-NOTE.md) for additional information.

Third-party materials remain subject to their respective licenses.

## Official channels

- GitHub: [github.com/wearezete](https://github.com/wearezete)

---

**We are ZETE.**

Born in Recife. Built for the world.
