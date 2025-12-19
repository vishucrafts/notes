# Modern Table Styling with CSS - Complete Guide

A comprehensive guide to styling tables with modern CSS techniques and UI/UX best practices.

## Table of Contents
1. [Foundation: Basic Table Structure](#foundation-basic-table-structure)
2. [Modern Layout Approaches](#modern-layout-approaches)
3. [Visual Styling Techniques](#visual-styling-techniques)
4. [Responsive Design Strategies](#responsive-design-strategies)
5. [Interactive Features](#interactive-features)
6. [Accessibility](#accessibility)
7. [Advanced Patterns](#advanced-patterns)
8. [Modern UI/UX Best Practices](#modern-uiux-best-practices)

---

## Foundation: Basic Table Structure

### Semantic HTML
```html
<table>
  <caption>User Data Table</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Email</th>
      <th scope="col">Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>John Doe</td>
      <td>john@example.com</td>
      <td>Admin</td>
    </tr>
  </tbody>
</table>
```

### Reset & Foundation Styles
```css
table {
  border-collapse: collapse;
  border-spacing: 0;
  width: 100%;
  font-variant-numeric: tabular-nums;
}
```

---

## Modern Layout Approaches

### 1. Display Grid (Table Alternative)
```css
.grid-table {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1px;
  background-color: #e5e7eb;
}

.grid-cell {
  background-color: white;
  padding: 1rem;
}
```

### 2. Flexbox Rows
```css
.flex-table {
  display: flex;
  flex-direction: column;
}

.flex-row {
  display: flex;
  border-bottom: 1px solid #e5e7eb;
}

.flex-cell {
  flex: 1;
  padding: 1rem;
}
```

### 3. CSS Subgrid (Modern Browser)
```css
.table-wrapper {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

.table-row {
  display: grid;
  grid-column: 1 / -1;
  grid-template-columns: subgrid;
}
```

### 4. Container Queries
```css
@container (min-width: 700px) {
  table {
    display: table;
  }
}

@container (max-width: 699px) {
  table, thead, tbody, th, td, tr {
    display: block;
  }
}
```

---

## Visual Styling Techniques

### 1. Zebra Striping (Alternating Rows)
```css
/* Modern approach with :nth-child */
tbody tr:nth-child(odd) {
  background-color: #f9fafb;
}

tbody tr:nth-child(even) {
  background-color: #ffffff;
}

/* With CSS variables */
:root {
  --table-row-odd: #f9fafb;
  --table-row-even: #ffffff;
}

tbody tr:nth-child(odd) {
  background-color: var(--table-row-odd);
}
```

### 2. Hover Effects
```css
/* Basic hover */
tbody tr:hover {
  background-color: #f3f4f6;
  transition: background-color 0.2s ease;
}

/* Elevated hover effect */
tbody tr {
  transition: all 0.2s ease;
}

tbody tr:hover {
  background-color: #f3f4f6;
  transform: scale(1.01);
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  position: relative;
  z-index: 1;
}

/* Column highlight on cell hover */
td {
  position: relative;
}

td:hover::after {
  content: '';
  position: absolute;
  top: -5000px;
  left: 0;
  height: 10000px;
  width: 100%;
  background-color: rgba(59, 130, 246, 0.05);
  pointer-events: none;
  z-index: -1;
}
```

### 3. Border Styles

#### Minimal Borders
```css
table {
  border-collapse: collapse;
}

th, td {
  border-bottom: 1px solid #e5e7eb;
  padding: 0.75rem 1rem;
}

thead tr {
  border-bottom: 2px solid #d1d5db;
}
```

#### Grid Borders
```css
th, td {
  border: 1px solid #e5e7eb;
  padding: 0.75rem 1rem;
}
```

#### No Borders (Clean)
```css
table {
  border-collapse: separate;
  border-spacing: 0 0.5rem;
}

tbody tr {
  background-color: white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

th, td {
  border: none;
  padding: 1rem;
}
```

### 4. Modern Color Schemes

#### Light Mode
```css
:root {
  --table-bg: #ffffff;
  --table-header-bg: #f9fafb;
  --table-border: #e5e7eb;
  --table-text: #111827;
  --table-header-text: #374151;
  --table-hover: #f3f4f6;
}
```

#### Dark Mode
```css
@media (prefers-color-scheme: dark) {
  :root {
    --table-bg: #1f2937;
    --table-header-bg: #111827;
    --table-border: #374151;
    --table-text: #f9fafb;
    --table-header-text: #e5e7eb;
    --table-hover: #374151;
  }
}

table {
  background-color: var(--table-bg);
  color: var(--table-text);
}

thead {
  background-color: var(--table-header-bg);
  color: var(--table-header-text);
}
```

### 5. Typography
```css
table {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: 0.875rem;
  line-height: 1.5;
}

thead th {
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-size: 0.75rem;
  color: #6b7280;
}

td {
  font-weight: 400;
}

/* Monospace for numbers */
td.numeric {
  font-family: 'SF Mono', Monaco, 'Courier New', monospace;
  font-variant-numeric: tabular-nums;
  text-align: right;
}
```

### 6. Spacing & Padding
```css
/* Comfortable spacing */
th, td {
  padding: 1rem 1.5rem;
}

/* Compact spacing */
.table-compact th,
.table-compact td {
  padding: 0.5rem 0.75rem;
}

/* Spacious */
.table-spacious th,
.table-spacious td {
  padding: 1.5rem 2rem;
}
```

---

## Responsive Design Strategies

### 1. Horizontal Scroll (Simple)
```css
.table-container {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

table {
  min-width: 600px;
}
```

### 2. Card Layout (Mobile)
```css
@media (max-width: 640px) {
  table, thead, tbody, th, td, tr {
    display: block;
  }

  thead tr {
    position: absolute;
    top: -9999px;
    left: -9999px;
  }

  tr {
    margin-bottom: 1rem;
    border: 1px solid #e5e7eb;
    border-radius: 0.5rem;
    padding: 1rem;
  }

  td {
    border: none;
    position: relative;
    padding-left: 50%;
  }

  td:before {
    content: attr(data-label);
    position: absolute;
    left: 1rem;
    font-weight: 600;
    color: #6b7280;
  }
}
```

### 3. Priority Columns
```css
/* Hide less important columns on mobile */
@media (max-width: 768px) {
  .priority-low {
    display: none;
  }
}

@media (max-width: 1024px) {
  .priority-medium {
    display: none;
  }
}
```

### 4. Responsive Font Sizing
```css
table {
  font-size: clamp(0.75rem, 2vw, 0.875rem);
}

th, td {
  padding: clamp(0.5rem, 2vw, 1rem);
}
```

---

## Interactive Features

### 1. Sortable Columns
```css
th.sortable {
  cursor: pointer;
  user-select: none;
  position: relative;
  padding-right: 2rem;
}

th.sortable:hover {
  background-color: #f3f4f6;
}

th.sortable::after {
  content: '↕';
  position: absolute;
  right: 0.75rem;
  opacity: 0.3;
  font-size: 0.875rem;
}

th.sortable.asc::after {
  content: '↑';
  opacity: 1;
}

th.sortable.desc::after {
  content: '↓';
  opacity: 1;
}
```

### 2. Selectable Rows
```css
tbody tr {
  cursor: pointer;
  transition: all 0.2s ease;
}

tbody tr.selected {
  background-color: #dbeafe;
  border-left: 3px solid #3b82f6;
}

/* Checkbox column */
td.checkbox {
  width: 40px;
  padding-left: 1rem;
}

input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}
```

### 3. Expandable Rows
```css
tr.expandable {
  cursor: pointer;
}

tr.expandable td:first-child::before {
  content: '▶';
  display: inline-block;
  margin-right: 0.5rem;
  transition: transform 0.2s ease;
}

tr.expandable.expanded td:first-child::before {
  transform: rotate(90deg);
}

tr.detail-row {
  background-color: #f9fafb;
  display: none;
}

tr.expanded + tr.detail-row {
  display: table-row;
}
```

### 4. Loading States
```css
.table-loading {
  position: relative;
  opacity: 0.6;
  pointer-events: none;
}

.table-loading::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    90deg,
    rgba(255, 255, 255, 0) 0%,
    rgba(255, 255, 255, 0.8) 50%,
    rgba(255, 255, 255, 0) 100%
  );
  animation: shimmer 1.5s infinite;
}

@keyframes shimmer {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}
```

### 5. Focus States
```css
th:focus-visible,
td:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: -2px;
  position: relative;
  z-index: 1;
}

/* For keyboard navigation */
tbody tr:focus-within {
  background-color: #f3f4f6;
  outline: 2px solid #3b82f6;
  outline-offset: -2px;
}
```

---

## Advanced Patterns

### 1. Sticky Headers
```css
thead {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

/* With offset for fixed navbar */
thead {
  position: sticky;
  top: 60px; /* navbar height */
}
```

### 2. Sticky First Column
```css
th:first-child,
td:first-child {
  position: sticky;
  left: 0;
  background-color: white;
  z-index: 5;
}

thead th:first-child {
  z-index: 15; /* Above both sticky header and column */
}
```

### 3. Fixed Layout
```css
table {
  table-layout: fixed;
  width: 100%;
}

th, td {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* Specific column widths */
.col-name { width: 30%; }
.col-email { width: 40%; }
.col-role { width: 30%; }
```

### 4. Nested Tables
```css
.parent-table {
  border: 2px solid #d1d5db;
}

.nested-table {
  margin: 1rem;
  border: 1px solid #e5e7eb;
}

.nested-table th,
.nested-table td {
  padding: 0.5rem;
  font-size: 0.875em;
}
```

### 5. Table with Summary Row
```css
tfoot {
  font-weight: 600;
  background-color: #f3f4f6;
  border-top: 2px solid #d1d5db;
}

tfoot td {
  padding: 1rem;
}
```

### 6. Comparison Table
```css
.comparison-table th {
  text-align: center;
  vertical-align: middle;
}

.comparison-table td {
  text-align: center;
}

.comparison-table .feature-col {
  text-align: left;
  font-weight: 500;
  background-color: #f9fafb;
}

.check {
  color: #10b981;
  font-size: 1.25rem;
}

.cross {
  color: #ef4444;
  font-size: 1.25rem;
}
```

### 7. Data Grid with Cell Borders
```css
.data-grid {
  border: 1px solid #d1d5db;
}

.data-grid th,
.data-grid td {
  border: 1px solid #e5e7eb;
  padding: 0.5rem;
}

.data-grid th {
  background-color: #f3f4f6;
  font-weight: 600;
  text-align: center;
}
```

---

## Modern UI/UX Best Practices

### 1. Elevated/Card Style Table
```css
.elevated-table {
  background-color: white;
  border-radius: 0.75rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1),
              0 1px 2px rgba(0, 0, 0, 0.06);
  overflow: hidden;
}

.elevated-table thead {
  background-color: #f9fafb;
}

.elevated-table tbody tr:last-child td {
  border-bottom: none;
}
```

### 2. Status Badges
```css
.badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 500;
  line-height: 1;
}

.badge-success {
  background-color: #d1fae5;
  color: #065f46;
}

.badge-warning {
  background-color: #fef3c7;
  color: #92400e;
}

.badge-error {
  background-color: #fee2e2;
  color: #991b1b;
}
```

### 3. Action Buttons
```css
.action-buttons {
  display: flex;
  gap: 0.5rem;
  justify-content: flex-end;
}

.action-btn {
  padding: 0.5rem 0.75rem;
  border: none;
  border-radius: 0.375rem;
  cursor: pointer;
  font-size: 0.875rem;
  transition: all 0.2s ease;
}

.action-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.action-btn-primary {
  background-color: #3b82f6;
  color: white;
}

.action-btn-secondary {
  background-color: #f3f4f6;
  color: #374151;
}
```

### 4. Empty State
```css
.table-empty {
  text-align: center;
  padding: 3rem 1rem;
  color: #6b7280;
}

.table-empty-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  opacity: 0.3;
}

.table-empty-message {
  font-size: 1.125rem;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.table-empty-description {
  font-size: 0.875rem;
}
```

### 5. Pagination
```css
.pagination {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-top: 1px solid #e5e7eb;
}

.pagination-info {
  color: #6b7280;
  font-size: 0.875rem;
}

.pagination-buttons {
  display: flex;
  gap: 0.5rem;
}

.pagination-btn {
  padding: 0.5rem 1rem;
  border: 1px solid #d1d5db;
  border-radius: 0.375rem;
  background-color: white;
  cursor: pointer;
  transition: all 0.2s ease;
}

.pagination-btn:hover:not(:disabled) {
  background-color: #f9fafb;
  border-color: #9ca3af;
}

.pagination-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.pagination-btn.active {
  background-color: #3b82f6;
  color: white;
  border-color: #3b82f6;
}
```

### 6. Search & Filter Bar
```css
.table-controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background-color: #f9fafb;
  border-bottom: 1px solid #e5e7eb;
  flex-wrap: wrap;
  gap: 1rem;
}

.search-box {
  position: relative;
  flex: 1;
  min-width: 200px;
  max-width: 400px;
}

.search-box input {
  width: 100%;
  padding: 0.5rem 0.75rem 0.5rem 2.5rem;
  border: 1px solid #d1d5db;
  border-radius: 0.375rem;
  font-size: 0.875rem;
}

.search-box::before {
  content: '🔍';
  position: absolute;
  left: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
}
```

### 7. Density Switcher
```css
.table-density-compact {
  --cell-padding: 0.5rem 0.75rem;
}

.table-density-normal {
  --cell-padding: 0.75rem 1rem;
}

.table-density-comfortable {
  --cell-padding: 1rem 1.5rem;
}

th, td {
  padding: var(--cell-padding, 0.75rem 1rem);
}
```

### 8. Progressive Disclosure
```css
.show-more-row {
  text-align: center;
  background-color: #f9fafb;
}

.show-more-btn {
  padding: 0.75rem 1.5rem;
  border: 1px solid #d1d5db;
  border-radius: 0.375rem;
  background-color: white;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.show-more-btn:hover {
  background-color: #f3f4f6;
}
```

---

## Accessibility

### 1. ARIA Attributes
```html
<table role="table" aria-label="User data table">
  <caption class="sr-only">List of users with name, email, and role</caption>
  <thead role="rowgroup">
    <tr role="row">
      <th role="columnheader" scope="col" aria-sort="ascending">Name</th>
    </tr>
  </thead>
</table>
```

### 2. Screen Reader Only Class
```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

### 3. Focus Indicators
```css
th:focus,
td:focus,
tr:focus {
  outline: 2px solid #3b82f6;
  outline-offset: -2px;
  position: relative;
  z-index: 1;
}

/* High contrast mode */
@media (prefers-contrast: high) {
  th:focus,
  td:focus {
    outline: 3px solid currentColor;
  }
}
```

### 4. Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Complete Example: Modern Data Table

```css
/* Container */
.modern-table-wrapper {
  background-color: white;
  border-radius: 0.75rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

/* Table */
.modern-table {
  width: 100%;
  border-collapse: collapse;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

/* Header */
.modern-table thead {
  background-color: #f9fafb;
  position: sticky;
  top: 0;
  z-index: 10;
}

.modern-table th {
  padding: 1rem 1.5rem;
  text-align: left;
  font-size: 0.75rem;
  font-weight: 600;
  color: #6b7280;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 2px solid #e5e7eb;
}

/* Body */
.modern-table tbody tr {
  border-bottom: 1px solid #e5e7eb;
  transition: background-color 0.2s ease;
}

.modern-table tbody tr:hover {
  background-color: #f9fafb;
}

.modern-table tbody tr:last-child {
  border-bottom: none;
}

.modern-table td {
  padding: 1rem 1.5rem;
  font-size: 0.875rem;
  color: #111827;
}

/* Responsive */
@media (max-width: 640px) {
  .modern-table-wrapper {
    overflow-x: auto;
  }

  .modern-table {
    min-width: 600px;
  }
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  .modern-table-wrapper {
    background-color: #1f2937;
  }

  .modern-table thead {
    background-color: #111827;
  }

  .modern-table th {
    color: #9ca3af;
    border-bottom-color: #374151;
  }

  .modern-table tbody tr {
    border-bottom-color: #374151;
  }

  .modern-table tbody tr:hover {
    background-color: #374151;
  }

  .modern-table td {
    color: #f9fafb;
  }
}
```

---

## Performance Considerations

### 1. Virtual Scrolling for Large Tables
```css
.virtual-table-container {
  height: 600px;
  overflow-y: auto;
  position: relative;
}

.virtual-table-viewport {
  position: relative;
  overflow: hidden;
}
```

### 2. Content Visibility
```css
tbody tr {
  content-visibility: auto;
  contain-intrinsic-size: auto 50px;
}
```

### 3. Will-change for Animations
```css
tbody tr:hover {
  will-change: background-color;
  background-color: #f3f4f6;
}
```

---

## Browser Support Notes

- **CSS Grid**: Excellent support in all modern browsers
- **Sticky positioning**: Full support (IE11 needs polyfill)
- **CSS Variables**: Supported in all modern browsers
- **Container Queries**: Growing support, check caniuse.com
- **Subgrid**: Limited support, use with fallbacks
- **Content-visibility**: Chromium only (as of 2024)

---

## Conclusion

Modern table styling combines:
- **Semantic HTML** for accessibility
- **CSS Grid/Flexbox** for flexible layouts
- **CSS Variables** for theming
- **Responsive strategies** for mobile
- **Interactive states** for better UX
- **Performance optimizations** for large datasets
- **Accessibility features** for all users

Choose techniques based on your specific needs, browser support requirements, and user experience goals.
