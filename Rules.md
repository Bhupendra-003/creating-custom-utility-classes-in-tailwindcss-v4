# Tailwind CSS v4 @utility Directive - Complete Guide

## Overview
The `@utility` directive in Tailwind CSS v4 is designed for creating simple, atomic utility classes. It has strict limitations to maintain consistency with Tailwind's design philosophy, NOT following these rules can break your code styles.

## ✅ What You CAN Use in @utility

### 1. Basic CSS Properties
```css
@utility my-button {
  background-color: #3b82f6 !important;
  padding: 0.5rem 1rem !important;
  border-radius: 0.375rem !important;
  color: white !important;
  border: none !important;
  cursor: pointer !important;
}
```

### 2. CSS Custom Properties (Variables)
```css
@utility brand-background {
  background-color: var(--brand-color) !important;
  color: var(--text-color) !important;
}
```

### 3. Transform and Animation Properties
```css
@utility scale-up {
  transform: scale(1.1) !important;
  transition: transform 0.2s ease !important;
}
```

### 4. Layout Properties
```css
@utility flex-center {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
}
```

## ❌ What You CANNOT Use in @utility

### 1. Pseudo-classes (:hover, :focus, :active, etc.)
```css
/* ❌ WRONG */
@utility button-hover:hover {
  background-color: red !important;
}

/* ✅ CORRECT */
@utility my-button {
  background-color: blue !important;
}
.my-button:hover {
  background-color: red !important;
}
```

### 2. Pseudo-elements (::before, ::after, ::placeholder, etc.)
```css
/* ❌ WRONG */
@utility input-placeholder::placeholder {
  color: gray !important;
}

/* ✅ CORRECT */
@utility my-input {
  border: 1px solid #ccc !important;
}
.my-input::placeholder {
  color: gray !important;
}
```

### 3. Media Queries (Responsive Design)
```css
/* ❌ WRONG */
@media (min-width: 768px) {
  @utility responsive-grid {
    grid-template-columns: repeat(2, 1fr) !important;
  }
}

/* ✅ CORRECT */
@utility base-grid {
  display: grid !important;
  grid-template-columns: 1fr !important;
  gap: 1rem !important;
}
@media (min-width: 768px) {
  .base-grid {
    grid-template-columns: repeat(2, 1fr) !important;
  }
}
```

### 4. @apply Directive
```css
/* ❌ WRONG */
@utility card {
  @apply bg-white p-4 rounded-lg shadow;
}

/* ✅ CORRECT */
@utility card {
  background-color: white !important;
  padding: 1rem !important;
  border-radius: 0.5rem !important;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1) !important;
}
```

### 5. CSS Nesting
```css
/* ❌ WRONG */
@utility nav-menu {
  background: white;
  
  a {
    color: blue;
  }
}

/* ✅ CORRECT */
@utility nav-menu {
  background-color: white !important;
}
.nav-menu a {
  color: blue !important;
}
```

### 6. Complex Selectors
```css
/* ❌ WRONG */
@utility form-input input[type="text"] {
  border: 1px solid gray !important;
}

/* ✅ CORRECT */
@utility form-input {
  display: block !important;
  width: 100% !important;
}
.form-input input[type="text"] {
  border: 1px solid gray !important;
}
```

## 📋 Best Practices

### 1. Keep It Atomic
Each `@utility` should serve a single, clear purpose:
```css
/* ✅ Good - Single purpose */
@utility text-center {
  text-align: center !important;
}

/* ❌ Avoid - Multiple unrelated styles */
@utility kitchen-sink {
  text-align: center !important;
  background-color: red !important;
  position: absolute !important;
  z-index: 999 !important;
}
```

### 2. Use Meaningful Names
```css
/* ✅ Descriptive and clear */
@utility card-shadow {
  box-shadow: 0 4px 6px rgba(0,0,0,0.1) !important;
}

/* ❌ Vague or confusing */
@utility thing {
  box-shadow: 0 4px 6px rgba(0,0,0,0.1) !important;
}
```

### 3. Prefer CSS Custom Properties for Theme Values
```css
/* ✅ Flexible and maintainable */
@utility brand-button {
  background-color: var(--brand-primary) !important;
  color: var(--brand-text) !important;
}

/* ❌ Hard-coded values */
@utility brand-button {
  background-color: #3b82f6 !important;
  color: white !important;
}
```

## 🔧 Migration Pattern from v3 to v4

### From @layer utilities with @apply
```css
/* Tailwind v3 */
@layer utilities {
  .my-button {
    @apply bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600;
  }
}

/* Tailwind v4 - Split approach */
@utility my-button {
  background-color: #3b82f6 !important;
  color: white !important;
  padding: 0.5rem 1rem !important;
  border-radius: 0.375rem !important;
}
.my-button:hover {
  background-color: #2563eb !important;
}
```

## 📁 Recommended File Structure

```css
/* ===== UTILITY CLASSES */
@utility container {
  margin: 0 auto !important;
  max-width: 80rem !important;
  padding: 0 1.25rem !important;
}

@utility flex-center {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
}

/* ===== PSEUDO-CLASSES & STATES */
.container:hover {
  /* hover styles */
}

.flex-center:focus {
  /* focus styles */
}

/* ===== RESPONSIVE STYLES */
@media (min-width: 640px) {
  .container {
    padding: 0 2rem !important;
  }
}

@media (min-width: 768px) {
  .flex-center {
    gap: 1rem !important;
  }
}

/* ===== COMPLEX SELECTORS */
.form-wrapper input[type="text"] {
  /* complex selector styles */
}

.navigation > li > a {
  /* nested selector styles */
}
```

## ⚡ Performance Benefits

Using `@utility` correctly provides:

1. **Better CSS ordering** - Tailwind can optimize the placement of utilities in the compiled CSS
2. **Smaller bundle size** - Atomic utilities prevent style duplication
3. **Consistent specificity** - All utilities have the same specificity level
4. **Tree-shaking friendly** - Unused utilities can be eliminated during build

## 🚨 Common Mistakes to Avoid

### 1. Mixing @utility with Media Queries
```css
/* ❌ Wrong */
@media (min-width: 768px) {
  @utility large-text {
    font-size: 2rem !important;
  }
}
```

### 2. Using @utility for Component-like Styles
```css
/* ❌ Wrong - This is a component, not a utility */
@utility card-component {
  background: white !important;
  padding: 2rem !important;
  border-radius: 0.5rem !important;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1) !important;
  position: relative !important;
}
```

### 3. Overusing !important
While `!important` is often necessary for utilities, use it judiciously:
```css
/* ✅ Good - When you need to override */
@utility override-color {
  color: red !important;
}

/* ✅ Also fine - When not overriding */
@utility base-margin {
  margin: 1rem;
}
```

## 📖 Summary

The `@utility` directive in Tailwind v4 is powerful but constrained by design. Remember:

- **Use it for**: Simple, atomic CSS properties
- **Avoid it for**: Pseudo-classes, media queries, complex selectors, @apply
- **Separate concerns**: Keep utilities atomic, handle complexity with regular CSS
- **Stay consistent**: Follow Tailwind's philosophy of utility-first design

This approach ensures your utilities remain maintainable, performant, and aligned with Tailwind's design principles.
