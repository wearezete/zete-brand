# ZETE — Typography Guidelines

Version: 1.0.0

## 1. Typography philosophy

ZETE's typography reflects the company's commitment to simplicity, technical excellence, creativity and accessibility.

The typography system combines geometric precision with a human and approachable visual language.

A single typeface is used throughout institutional communication to ensure consistency, flexibility and visual recognition.

## 2. Official typeface

| Attribute | Definition |
|---|---|
| Typeface | Manrope |
| Classification | Geometric Sans Serif |
| License | SIL Open Font License 1.1 |
| Available weights | 200–800 |
| Format | Static and variable fonts |
| Source | https://fonts.google.com/specimen/Manrope |

Manrope is the exclusive institutional typeface of ZETE.

It should be used across:

- Institutional websites
- Presentations
- Commercial materials
- Reports and publications
- Social media
- Marketing campaigns
- Institutional documents
- Corporate digital interfaces

## 3. Font weights

| Weight | Name | Recommended application |
|---|---|---|
| 200 | ExtraLight | Decorative typography |
| 300 | Light | Large editorial compositions |
| 400 | Regular | Body text and descriptions |
| 500 | Medium | Supporting text and navigation |
| 600 | SemiBold | Subheadings, labels and emphasis |
| 700 | Bold | Headings and buttons |
| 800 | ExtraBold | Display typography and headlines |

Regular, Medium, SemiBold, Bold and ExtraBold are the preferred weights for institutional communication.

ExtraLight and Light should be used sparingly, particularly in digital interfaces.

## 4. Typography scale

| Token | Size | Weight | Line height |
|---|---|---|---|
| Display XL | 72px | 800 | 1.10 |
| Display | 56px | 800 | 1.10 |
| Heading 1 | 48px | 700 | 1.20 |
| Heading 2 | 36px | 700 | 1.25 |
| Heading 3 | 28px | 600 | 1.30 |
| Heading 4 | 22px | 600 | 1.35 |
| Body Large | 18px | 400 | 1.60 |
| Body | 16px | 400 | 1.60 |
| Body Small | 14px | 400 | 1.50 |
| Label | 12px | 600 | 1.40 |
| Caption | 12px | 400 | 1.50 |

This scale provides a reference for desktop layouts and should be adapted responsively for smaller screens.

## 5. Typography colors

Typography should follow the official ZETE color guidelines.

| Color | HEX | Application |
|---|---|---|
| ZETE Charcoal | #363636 | Primary text and headings |
| ZETE Gray | #A0A0A0 | Decorative and non-essential typography |
| ZETE Deep Forest | #3E5945 | Highlights, labels and interactive text |
| ZETE White | #FFFFFF | Text on dark backgrounds |

Secondary text must maintain sufficient contrast against its background.

## 6. Letter spacing

| Application | Recommended tracking |
|---|---|
| Display typography | -0.04em |
| Large headings | -0.03em |
| Standard headings | -0.02em |
| Body text | 0 |
| Buttons | 0 |
| Uppercase labels | 0.08em |

Tracking values are recommendations and may be adjusted according to the composition.

## 7. Typography principles

- Maintain a clear visual hierarchy.
- Prioritize readability over decoration.
- Use whitespace to establish visual rhythm.
- Avoid unnecessary variations in font size and weight.
- Avoid excessive uppercase typography.
- Use bold typography intentionally.
- Maintain consistent alignment and spacing.
- Avoid artificial italic styling and font distortion.

## 8. Digital implementation

Manrope should preferably be implemented as a variable font in digital applications.

Self-hosted WOFF2 files are recommended for production websites to improve control over performance and external dependencies.

### CSS design tokens

```css
:root {
  /* Font family */
  --zete-font-family: "Manrope", system-ui, sans-serif;

  /* Font weights */
  --zete-font-extralight: 200;
  --zete-font-light: 300;
  --zete-font-regular: 400;
  --zete-font-medium: 500;
  --zete-font-semibold: 600;
  --zete-font-bold: 700;
  --zete-font-extrabold: 800;

  /* Font sizes */
  --zete-text-xs: 0.75rem;
  --zete-text-sm: 0.875rem;
  --zete-text-base: 1rem;
  --zete-text-lg: 1.125rem;
  --zete-heading-4: 1.375rem;
  --zete-heading-3: 1.75rem;
  --zete-heading-2: 2.25rem;
  --zete-heading-1: 3rem;
  --zete-display: 3.5rem;
  --zete-display-xl: 4.5rem;

  /* Line heights */
  --zete-leading-tight: 1.1;
  --zete-leading-heading: 1.25;
  --zete-leading-normal: 1.5;
  --zete-leading-relaxed: 1.6;
}
```

## 9. Accessibility

All institutional digital applications should aim for WCAG AA compliance.

Typography must support:

- Sufficient color contrast
- Responsive text scaling
- Comfortable reading sizes
- Clear heading hierarchy
- Adequate line spacing
- User-defined accessibility preferences

Decorative font weights and low-contrast colors should not be used for essential information.

## 10. Logo independence

The official ZETE logo is a custom wordmark.

Manrope must not be used to recreate, replace or modify the official logo.

Only approved assets maintained in the brand repository should be used.

## 11. Product independence

Products developed by ZETE may maintain independent typography systems according to their own identity and functional requirements.

Manrope is the institutional typeface of ZETE, not a mandatory typeface for SOFI or future products.

---

**ZETE — Brand Guidelines**
