---
name: blazor-ui-and-state-management
description: Build and maintain Blazor user interfaces, layouts, forms, reusable UI components, responsive designs, RTL support, and component or application state management using the project's existing UI framework and conventions.
---

# Blazor UI and State Management

## Purpose
Build consistent, responsive, accessible, and maintainable Blazor user interfaces. Manage component and application state using the project's existing UI framework and architectural conventions.

## 1. Inspect the Existing UI Architecture

Before changing the UI:
- Identify the UI component library and its version.
- Inspect existing layouts, themes, shared components, and design tokens.
- Determine whether the project uses MudBlazor, another component library, or custom components.
- Inspect existing form, dialog, notification, navigation, and grid implementations.
- Identify RTL, localization, responsive, and accessibility requirements.
- Reuse existing components and visual conventions.

Do not assume MudBlazor or any other UI library is available in every project.

## 2. Component-Based UI Design

- Build reusable UI components when they provide clear value.
- Keep components focused and avoid oversized components.
- Use parameters and callbacks for component communication.
- Separate reusable presentation components from feature-specific behavior.
- Follow existing naming, folder, and component API conventions.
- Avoid duplicating existing framework or shared component functionality.
- Keep UI components configurable without exposing unnecessary internal implementation details.

## 3. MudBlazor and Component Libraries

When MudBlazor is used:
- Follow the installed MudBlazor version and its API.
- Reuse existing MudBlazor components, themes, providers, and configuration.
- Follow established patterns for dialogs, snackbars, menus, forms, tables, and other controls.
- Respect the project's theme and design conventions.
- Avoid mixing incompatible component library versions.
- Do not replace or upgrade the UI library without approval.
- Prefer existing project abstractions and wrappers when they are part of the application architecture.

For other UI libraries, follow their existing version, configuration, and project-specific conventions.

## 4. Layout and Navigation

- Follow existing layout and navigation architecture.
- Keep navigation consistent across pages.
- Respect authentication-dependent navigation and authorization visibility.
- Reuse existing breadcrumbs, menus, tabs, drawers, and navigation components.
- Avoid duplicating layout logic across pages.
- Preserve the existing application shell unless a redesign is requested.

## 5. Forms and User Input

- Use the project's established form components and validation mechanisms.
- Follow the existing model and validation conventions.
- Provide clear labels, required-field indicators, and validation feedback.
- Handle loading, submission, success, and failure states.
- Prevent accidental duplicate submissions when appropriate.
- Preserve user input when validation or submission fails.
- Respect accessibility and keyboard navigation.
- Do not treat client-side validation as a replacement for backend validation.

## 6. State Management

- Use local component state for state that belongs to a single component.
- Use parameters and callbacks for parent-child state communication.
- Use cascading values or shared state services only when their scope and lifetime are appropriate.
- Follow the project's existing state-management pattern.
- Avoid unnecessary global state.
- Avoid duplicating the same state across multiple components.
- Define clear ownership for mutable state.
- Notify the UI correctly when state changes.
- Respect the differences between Server and WebAssembly execution models.
- Consider serialization and persistence requirements when state crosses rendering or hosting boundaries.

Do not introduce a new state-management library without a clear requirement and approval.

## 7. Responsive Design

- Ensure interfaces work across supported desktop, tablet, and mobile screen sizes.
- Follow existing breakpoints and responsive layout conventions.
- Use flexible layouts where appropriate.
- Check grids, tables, forms, dialogs, navigation, and interactive controls on smaller screens.
- Avoid fixed dimensions that unnecessarily restrict content.
- Preserve usability with large datasets and variable-length content.

## 8. RTL and Localization

- Respect the application's configured language direction and localization model.
- When RTL is required, use the existing RTL configuration and component-library support.
- Check alignment, spacing, icons, menus, forms, grids, and dialogs in RTL.
- Prefer logical CSS properties where appropriate.
- Avoid hardcoded left/right assumptions.
- Do not change global culture, localization, or direction settings without approval.
- Ensure formatted dates, numbers, and messages follow the application's localization conventions.

## 9. Accessibility and Visual Consistency

- Use semantic elements and accessible labels.
- Support keyboard navigation and visible focus indicators.
- Maintain appropriate color contrast.
- Do not rely on color alone to communicate important states.
- Provide meaningful alternative text for informative images.
- Avoid unnecessary animations and respect reduced-motion preferences when applicable.
- Maintain consistency with the existing design system.
- Avoid broad visual changes outside the requested scope.

## 10. Styling and CSS Isolation

- Follow the project's existing CSS organization.
- Use component-scoped styles when appropriate.
- Avoid unintended global CSS changes.
- Reuse theme variables, design tokens, spacing, typography, and colors.
- Avoid excessive `!important` declarations.
- Understand CSS isolation behavior and its limitations with child components and third-party libraries.
- Use supported customization mechanisms for the component library.
- Do not modify shared theme or framework styles without approval.

## 11. Verification and Reporting

- Verify affected pages and interactive components when possible.
- Check responsive behavior and RTL layout when relevant.
- Verify form validation and state transitions.
- Check browser console errors when possible.
- Do not claim visual or browser testing unless it was actually performed.
- Communicate in Persian.
- Keep progress updates and final reports concise and proportional to the task.
