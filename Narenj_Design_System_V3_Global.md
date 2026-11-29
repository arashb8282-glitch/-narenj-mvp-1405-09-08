# Narenj — Global Design System V3

**Source:** Narenj Design System V3 — 1405-08-30 (16-page Adobe Illustrator document).  
**Scope:** All existing and future Narenj interfaces. **Audience:** ages 9–11 (source page 1).  
**Language:** English implementation instructions; Persian RTL product UI.

## 0. Binding project instructions

Treat this document and the original V3 visual reference as the project-wide design contract. Product requirements determine functionality and information architecture; V3 determines visual presentation. Reuse existing tokens, components, assets and interaction patterns. Do not redesign unrelated pages or navigation. Keep the current hamburger menu unless explicitly instructed otherwise.

**Approved override:** The global page background MUST be pure white `#FFFFFF` on every viewport. Never use pale orange, cream, beige, blue or green as the global page canvas. Approved contextual hero/illustration surfaces and cream component cards remain permitted. This override supersedes full-page tinted backgrounds in the visual samples. All other V3 specifications remain unchanged.

## 1. Color palette (source page 1)

| Role | Name | Hex |
|---|---|---|
| Brand | Orange | `#FF5C0C` |
| Accent | Sky Pop | `#2BA0FF` |
| Accent | Highlighter Yellow | `#F5E211` |
| Accent | Fresh Grass | `#8ED461` |
| Accent | Coral Pop | `#FF705D` |
| Accent | Sticky Note Green | `#E1EB80` |
| Neutral | Black ink | `#1D1D1B` |
| Neutral | Warm gray text | `#3C3C3C` |
| Neutral | Warm gray lines | `#686562` |
| Neutral | Hairline Mist | `#D5D5D4` |
| Neutral | Drafting blue | `#C5D3E8` |
| Neutral | White | `#FFFFFF` |
| Neutral | Sandstone | `#E0DBCE` |
| Neutral | Cream Paper | `#F5F1E4` |
| Neutral | Drafting yellow | `#F9F4AE` |

### Orange brand scale

| Level | Hex | Source usage |
|---|---|---|
| 50 | `#FFF2EB` | Subtle background (local surfaces only) |
| 100 | `#FFE5D8` | Selected background |
| 200 | `#FFCBB1` | Border |
| 300 | `#FF9D6D` | Decorative elements |
| 500 | `#FF5C0C` | Primary / CTA |
| 600 | `#EC5C17` | Hover |
| 700 | `#C74809` | Active / emphasis |
| 800 | `#9E3908` | High-contrast text |

## 2. Typography foundation (source page 2)

| Property | Value | Description |
| --- | --- | --- |
| Primary Font Family | Abar Low | Primary Persian typeface |
| Desktop Base Size | 18px | Default desktop body text |
| Mobile Base Size | 16px | Default mobile body text |
| Base Font Weight | 400 | Regular |
| Text Direction | RTL | Right-to-left |
| Text Alignment | Start | Direction-aware alignment |
| Letter Spacing | Normal | Default character spacing |
| Font Format | WOFF2 | Preferred web font format |
| Font Loading | Swap | Display fallback while loading |
| Font Weights | 400 / 500 / 600 / 700 | Subject to Abr font support |
| Font Size Unit | rem | Relative font sizing |
| Line Height Unit | Unitless | Proportional line height |

## 3. Responsive breakpoints (source page 3)

| Device | Viewport Width | Design Frame | Max Content Width | Horizontal Padding |
| --- | --- | --- | --- | --- |
| Mobile | 320·767px | 390px | 100% | 20px |
| Tablet | 768·1023px | 768px | 100% | 32px |
| Laptop / Desktop | 1024·1599px | 1440px | 1200px | 36px |
| Large Desktop | 1600px+ | 1920px | 1200px | 48px |

## 4. Responsive typography scale (source page 4)

| Style Name | Token | Desktop | Tablet | Mobile | Weight | Line Height |
| --- | --- | --- | --- | --- | --- | --- |
| Extra Large Display | display-lg | 96px | 72px | 48px | 700 | 1.15 |
| Large Display | display | 72px | 56px | 40px | 700 | 1.20 |
| Extra Large Heading | heading-xl | 56px | 44px | 36px | 700 | 1.25 |
| Large Heading | heading-lg | 44px | 36px | 30px | 700 | 1.30 |
| Medium Heading | heading-md | 36px | 30px | 26px | 600 | 1.35 |
| Small Heading | heading-sm | 30px | 26px | 24px | 600 | 1.40 |
| Subheading | subheading | 24px | 22px | 20px | 600 | 1.50 |
| Large Body | body-lg | 20px | 18px | 18px | 400 | 1.80 |
| Default Body | body | 18px | 16px | 16px | 400 | 1.80 |
| Small Body | body-sm | 16px | 16px | 14px | 400 | 1.75 |
| Caption | caption | 14px | 14px | 12px | 400 | 1.60 |
| Overline | overline | 12px | 12px | 12px | 500 | 1.50 |

## 5. Calculated line heights (source page 5)

| Token | Desktop | Tablet | Mobile |
| --- | --- | --- | --- |
| display-lg | 110.4px | 82.8px | 55.2px |
| display | 86.4px | 67.2px | 48px |
| heading-xl | 70px | 55px | 45px |
| heading-lg | 57.2px | 46.8px | 39px |
| heading-md | 48.6px | 40.5px | 35.1px |
| heading-sm | 42px | 36.4px | 33.6px |
| subheading | 36px | 33px | 30px |
| body-lg | 36px | 32.4px | 32.4px |
| body | 32.4px | 28.8px | 28.8px |
| body-sm | 28px | 28px | 24.5px |
| caption | 22.4px | 22.4px | 19.2px |
| overline | 18px | 18px | 18px |

## 6. Typography usage guidelines (source page 6)

| Token | Recommended Usage | HTML Element |
| --- | --- | --- |
| display-lg | Large promotional headlines | h1 |
| display | Landing page hero titles | h1 |
| heading-xl | Main page titles | h1 |
| heading-lg | Major section headings | h2 |
| heading-md | Section headings | h2 / h3 |
| heading-sm | Card group headings | h3 |
| subheading | Card titles and feature headings | h3 / h4 |
| body-lg | Introductory paragraphs | p |
| body | Main content and descriptions | p |
| body-sm | Secondary text and form descriptions | p / label |
| caption | Metadata and helper text | small / span |
| overline | Eyebrows and short labels | span |
| feedback-label | Exercise feedback label | span |
| result-number | Answer number badge | span |

## 7. Component typography mapping (source page 7)

| Component | Typography Token | Font Weight |
| --- | --- | --- |
| Main Navigation | body-sm | 500 |
| Hero Heading | heading-xl | 700 |
| Hero Description | body-lg | 400 |
| Section Heading | heading-lg | 700 |
| Feature Card Heading | subheading | 600 |
| Feature Card Description | body-sm | 400 |
| Primary Button | body-sm | 600 |
| Secondary Button | body-sm | 500 |
| Input Label | body-sm | 500 |
| Input Value | body | 400 |
| Form Helper Text | caption | 400 |
| Accordion Question | body-sm | 600 |
| Accordion Answer | body | 400 |
| Footer Navigation | caption | 400 |
| Badge / Status Label | overline | 500 |
| Result Feedback | Label feedback-label | 700–600 |
| Answer Number | result-number | 700 |
| Learning Page Title | heading-sm | 600 |
| Exercise Title | subheading | 600 |

## 8. Typography implementation rules (source page 8)

| Rule | Specification |
| --- | --- |
| Font Size Unit | rem |
| Root Font Size | 16px (100% browser default) |
| Line Height Unit | Unitless |
| Letter Spacing | Normal |
| Responsive Breakpoints | 768px / 1024px |
| Text Direction | RTL |
| Text Alignment | Start |
| Mobile Body Text | 16px minimum recommended |
| Font Weight | Supported Abr weights only |
| Text Wrapping | Enabled |
| Fixed Text Height | Avoid for multiline text |
| Large Screen Typography | Same as Desktop |
| Accessibility | Support browser text scaling |
| Font Fallback | Required |
| Figma / CSS Naming | Consistent token names |
| Feedback labels | Allow wrapping; avoid clipped Persian glyphs |
| Status communication | Color + icon + text; never color alone |
| Status contrast | Validate text and icon contrast per surface |
| Semantic namespace | Learning.status. distinct from system alert states |

## 9. Border radius (source page 9)

| Element | Value |
|---|---:|
| Small / chips | 10px |
| Navigation | 50px |
| General cards | 50px |
| Buttons | 50px |
| Illustration containers | 63.75px |
| Learning controls | 16px |
| Learning/result cards | 24px |
| Pill | 9999px |

## 10. Component visual references (source page 10)

- Rounded orange buttons with a circular directional-arrow area; mirror directional arrows for RTL. The source shows default, lighter hover, darker alternate default, and muted gray disabled examples. The palette table specifies Orange 600 for hover, whereas the visual hover sample appears lighter; use the explicit token table for new implementation and flag the discrepancy for approval before changing existing approved buttons.
- Cream surfaces with optional subtle sandstone bottom depth; avoid heavy floating shadows. Orange raised controls use a darker orange bottom edge.
- Feature cards combine a short title, supporting text, a compact colored label, and an existing geometric character or icon.
- Result cards use cream outer surfaces and white inner label strips with colored number badges, icons and character artwork.

| Learning status | Persian label | Visual reference |
|---|---|---|
| Submitted | پاسخ ثبت شده | Blue sparkle and blue number badge; orange character on lime tile |
| Correct | پاسخ درست | Green check and green number badge; blue character on yellow tile |
| Needs attention | پاسخ نیازمند توجه | Coral cross on peach surface; orange number badge; green character on coral tile |

These are learning feedback states, not generic system alerts. Preserve the distinct `Learning.status` namespace. Exact disabled colors, shadow offsets, component dimensions and feedback-label/result-number font sizes are not numerically specified in V3; reuse approved existing component values or request clarification.

## 11. Visual samples (source pages 11–16)

| Page | Reference content |
|---|---|
| 11 | Blue rounded plush character with raised arms and green check; white canvas. |
| 12 | Blue square plush character holding orange mug, star and orbital accents; pale blue illustration context. |
| 13 | Orange plush character with green tuft, pencil and math props; pale warm illustration context. |
| 14 | Green plush character with pencil and math symbols; pale green illustration context. |
| 15 | White results screen, three feedback cards (submitted, correct, needs attention), encouraging heading and orange return action. |
| 16 | Group of blue, green and orange plush characters with math activity and restrained pale blue organic shapes. |

Preserve the original character proportions, colors, materials, tactile texture, soft lighting and recognizable expressions. Use existing approved assets, not generic stock characters. Keep illustration accents local to their containers; the global canvas remains white. The original AI file remains the authoritative visual reference for details that text cannot reproduce.

## 12. Implementation rules (project instructions)

- Use semantic design tokens and shared components. Set `--page-background: #FFFFFF` and keep `--surface-cream: #F5F1E4` separate.
- Set `lang="fa"` and `dir="rtl"` for Persian screens; use logical CSS properties and direction-aware alignment. Use Persian numerals in ordinary UI copy; preserve mathematical notation where required by product specifications.
- Use rem for type sizes (16px root); convert the source px scale by dividing by 16. Keep line heights unitless. Use desktop typography at large desktop widths.
- Use the actual approved Abar Low font files and supported weights. WOFF2 is preferred, not a reason to rename or fake an existing WOFF asset. Do not silently substitute Abar Mid for Abar Low or synthesize unsupported weights. If assets are missing, report the gap and use a readable temporary fallback with font-display swap.
- Keep one clear primary action, use restrained secondary actions, avoid unnecessary nested cards, preserve generous whitespace and prevent clipping or overlap.
- Maintain visible focus, accessible names, keyboard interaction, sufficient contrast and comfortable touch targets. If a palette pairing fails contrast, choose an approved contrasting token rather than inventing a new palette. Never communicate status through color alone.
- Keep product logic separate from styling. Do not invent mastery, reward, recommendation or assessment rules.
- Preserve current header and hamburger navigation unless the user explicitly requests changes. Do not add a sidebar, horizontal navigation or bottom navigation to the current dashboard.
- Use responsive reflow, not scaled desktop screenshots. Test at 320, 390, 768, 1024, 1440, 1600 and 1920px; these are implementation test widths derived from source breakpoints, not additional breakpoints.

## 13. Acceptance checklist

- [ ] Global page background is pure white; contextual surfaces remain distinct.
- [ ] Every color is traceable to V3 or an approved existing component.
- [ ] Typography matches responsive tokens, weights and line heights.
- [ ] Radius matches the component category.
- [ ] RTL order, arrows, alignment and Persian text rendering are correct.
- [ ] Text wraps without clipping at mobile widths and browser zoom.
- [ ] Components reuse approved assets and interaction patterns.
- [ ] Status is communicated through text, icon and color.
- [ ] Contrast, keyboard focus and disabled states are checked.
- [ ] Existing navigation and unrelated pages remain unchanged.
- [ ] No unsupported product logic or design values are silently invented.
- [ ] Unresolved source discrepancies and missing assets are reported.

## 14. Source limitations and decision register

The only user-approved visual override is the white global page background. The implementation rules and checklist above operationalize the source and the user's instructions; they are not additional original V3 pages. V3 does not provide a complete numeric spacing scale, exact elevation tokens, all interactive state values, or all component dimensions. Do not claim those values are defined. Preserve existing approved implementations or request approval for new tokens. The source recommends minimum 16px mobile body text while explicitly defining smaller body-sm/caption/overline roles; retain those roles for secondary content and avoid using them as main reading text. The original AI visual samples should accompany this Markdown when exact artwork or visual matching is required.
