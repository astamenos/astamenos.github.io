---
layout: default
title: Design System
permalink: /design-system/
---

# Design System Specimen

This page showcases the design tokens and components of our system, moving from primitives to semantic roles, then to component-specific implementation.

## 1. Semantic Color Layer (Role-based)

These colors represent *roles* (e.g., "Primary", "Surface") rather than specific hex values. They are mapped to primitives in the background.

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 1rem;">
  <div class="primary" style="padding: 1rem; border-radius: 8px;">Primary</div>
  <div class="on-primary" style="padding: 1rem; border-radius: 8px;">On Primary</div>
  <div class="secondary" style="padding: 1rem; border-radius: 8px;">Secondary</div>
  <div class="on-secondary" style="padding: 1rem; border-radius: 8px;">On Secondary</div>
  <div class="tertiary" style="padding: 1rem; border-radius: 8px;">Tertiary</div>
  <div class="on-tertiary" style="padding: 1rem; border-radius: 8px;">On Tertiary</div>
  <div class="error" style="padding: 1rem; border-radius: 8px;">Error</div>
  <div class="on-error" style="padding: 1rem; border-radius: 8px;">On Error</div>
  <div class="surface" style="padding: 1rem; border-radius: 8px;">Surface</div>
  <div class="surface-variant" style="padding: 1rem; border-radius: 8px;">Surface Variant</div>
  <div class="outline" style="padding: 1rem; border-radius: 8px;">Outline (Border)</div>
  <div class="background" style="padding: 1rem; border-radius: 8px;">Background</div>
</div>

## 2. Component Tokens (Implementation)

Component tokens are specialized semantic aliases that define how a component uses the color layer. For example, instead of saying "use primary", a button says "use `btn-primary-bg`".

### Buttons

<div style="display: flex; flex-wrap: wrap; gap: 1rem; align-items: center;">
  <button class="btn btn--primary">Primary</button>
  <button class="btn btn--secondary">Secondary</button>
  <button class="btn btn--tertiary">Tertiary</button>
  <button class="btn btn--outline">Outline</button>
  <button class="btn btn--ghost">Ghost</button>
</div>

### Cards

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 1.5rem;">
  <div class="card">
    <h3>Standard Card</h3>
    <p>This card uses the default surface and on-surface semantic tokens.</p>
    <button class="btn btn--primary" style="width: 100%;">Action</button>
  </div>

  <div class="card card--variant">
    <h3>Variant Card</h3>
    <p>Uses the surface-variant semantic role for subtle differentiation.</p>
    <button class="btn btn--secondary" style="width: 100%;">Action</button>
  </div>

  <div class="card card--outlined">
    <h3>Outlined Card</h3>
    <p>Uses the outline semantic role instead of shadows and fills.</p>
    <button class="btn btn--outline" style="width: 100%;">Action</button>
  </div>
</div>

## 3. Typography (Testing system tokens)

<div style="padding: 2rem; border: 1px solid var(--md-sys-color-outline); border-radius: 8px;">
  <p class="primary" style="font-weight: bold;">This is primary text.</p>
  <p class="secondary">This is secondary text.</p>
  <p class="tertiary">This is tertiary text.</p>
  <div class="error" style="padding: 1rem; margin-top: 1rem; border-radius: 4px;">Error Message Box (Semantic Error Role)</div>
</div>
