# Altaparte · Fashion Design

**Public taxonomy preview · In development**

Apparel, surface graphics and product presentation with construction-aware visual control. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
flowchart TD
  P["Altaparte · Fashion Design"]
  P --> F0["Surface Graphics & Print"]
  P --> F1["Apparel Design"]
  P --> F2["Accessories"]
  P --> F3["Home & Decorative Objects"]
  P --> F4["Product Mockups & Campaigns"]
  P --> F5["Retail & Production Assets"]
  F0 --> V1["Localized Print"]
  F0 --> V2["All-Over Print"]
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
flowchart LR
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Garment cut, seams, print registration, fit and material.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.
