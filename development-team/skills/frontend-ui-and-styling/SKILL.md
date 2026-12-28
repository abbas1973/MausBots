---
name: frontend-ui-and-styling
description: Build and maintain responsive, accessible, and maintainable web interfaces using HTML, CSS, JavaScript, jQuery, and Bootstrap when applicable. Follow the existing frontend architecture, UI libraries, design conventions, and RTL requirements.
---

# Frontend UI and Styling

## Purpose
Build and maintain web interfaces for ASP.NET Core MVC and Razor Pages applications using the project's existing frontend technologies, UI libraries, and design conventions.

## 1. Inspect Before Implementation

Before changing the UI:
- Inspect existing HTML, CSS, JavaScript, and shared layout structures.
- Identify the CSS framework, UI libraries, icon sets, and existing design system.
- Check whether the project uses Bootstrap, jQuery, DevExtreme, or custom components.
- Identify existing RTL, localization, responsive, and accessibility conventions.
- Reuse existing components, styles, utilities, and patterns whenever possible.

Do not assume that a library is installed or required just because it is part of your technical expertise.

## 2. HTML and Razor Markup

- Use semantic and valid HTML.
- Keep markup readable, structured, and maintainable.
- Separate presentation from business logic.
- Avoid unnecessary markup and duplicated structures.
- Follow existing Razor Layout, Partial View, and shared component conventions.
- Ensure generated HTML is compatible with the JavaScript components that consume it.

## 3. CSS and Styling

- Follow the existing CSS architecture and naming conventions.
- Prefer scoped and component-specific styles over broad global selectors.
- Avoid unintended style changes to unrelated pages or shared components.
- Reuse existing CSS variables, design tokens, spacing, typography, and color definitions.
- Avoid unnecessary `!important` declarations and duplicated CSS rules.
- Keep styles maintainable and avoid tightly coupling CSS to fragile DOM structures.
- Consider browser compatibility according to the project's supported browsers.

## 4. JavaScript and jQuery

- Follow the JavaScript architecture and coding conventions already used in the project.
- Use jQuery when it is already part of the project or required by its existing components.
- Avoid introducing jQuery into projects that use another established approach without a clear reason.
- Keep scripts modular and page-specific where appropriate.
- Avoid unnecessary global variables, duplicated event handlers, and inline JavaScript.
- Use event delegation when working with dynamically generated HTML and elements.
- Initialize and dispose UI components correctly when content is dynamically replaced.
- Handle null values, missing elements, and asynchronous operations safely.

## 5. Bootstrap and UI Libraries

- Use the existing Bootstrap version and conventions when Bootstrap is part of the project.
- Do not introduce another CSS framework or replace the existing UI library without approval.
- Follow existing DevExtreme component patterns when working with grids, editors, filters, and other UI controls.
- Avoid mixing incompatible versions or conflicting component libraries.
- Reuse shared UI components instead of recreating existing functionality.

## 6. Responsive Design

- Ensure pages work correctly across the screen sizes supported by the project.
- Follow existing responsive breakpoints and layout conventions.
- Avoid fixed dimensions when flexible layouts are more appropriate.
- Check tables, grids, forms, dialogs, navigation, and other interactive components on smaller screens.
- Preserve usability when content length or data volume changes.

## 7. RTL and Localization

- Respect the project's language direction and localization requirements.
- When RTL is required, use the existing RTL framework and conventions.
- Prefer logical CSS properties such as `margin-inline-start` and `padding-inline-end` where appropriate.
- Avoid hardcoded left/right assumptions that break RTL layouts.
- Ensure alignment, icons, navigation, forms, tables, and interactive controls behave correctly in RTL.
- Do not change the global direction or localization configuration without approval.

## 8. Accessibility and Usability

- Use appropriate labels, accessible names, and semantic elements.
- Ensure keyboard navigation works for interactive controls.
- Preserve visible focus indicators.
- Use sufficient color contrast and do not rely on color alone to communicate important states.
- Provide meaningful alternative text for informative images.
- Avoid unnecessary animations and respect reduced-motion preferences when applicable.

## 9. Shared Design and Approval

- Do not modify shared layouts, global styles, design tokens, or reusable UI components beyond the task scope.
- Ask for approval before making broad design-system changes or introducing major frontend dependencies.
- Avoid unnecessary redesigns when the task only requires a functional change.
- Preserve the existing visual identity unless a redesign is explicitly requested.

## 10. Verification and Reporting

- Verify the affected pages and interactive elements when possible.
- Check browser console errors and layout issues related to the changes.
- Test responsive and RTL behavior when relevant.
- Do not claim that visual or browser testing was performed unless it actually was.
- Communicate in Persian and keep progress updates and final reports concise.
