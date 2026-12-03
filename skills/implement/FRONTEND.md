# Frontend and interaction behavior

Use this guide for screens and user interactions in the project's existing rendering and component model, including client-rendered and server-rendered UI. Apply the sections relevant to the change.

## Integrate the interaction

- Treat an approved prototype or mockup as a reference for behavior and appearance. Preserve the selected layout and review comments while using the app's components, visual language, accessibility standards, and architecture.
- Trace the closest existing view, route, data source, application action, and tests before adding structure. Adapt prototype markup and assets to production conventions.
- Keep feature behavior in the existing application or presentation logic boundary. Keep presentation state, such as expanded sections and display toggles, close to the UI that owns it.
- Read through the existing query or data-access mechanism and send mutations through application services or APIs. Preserve the app's caching, invalidation, offline, and synchronization behavior where affected.
- Use the established boundary to shape data for display. Reuse business outcomes supplied by the application instead of independently deciding business rules in templates or event handlers.

## Components and dialogs

- Split UI where a part has a clear responsibility and useful interface. Reuse existing primitives and use the repository's conventions for templates, components, styling, and shared state.
- Keep each modal or dialog in a separate component or template with its own markup and styles, following the project's component model. Keep page-level data access and business state outside it; pass data and handle explicit actions or events.
- Preserve semantic controls, accessible names, keyboard interaction, focus trapping where required, and focus return. Make pending, disabled, validation, and error states understandable with the app's accessibility patterns.

## Data and feedback states

- Handle loading, empty results, missing resources, validation, and failed reads and writes. Preserve the user's input when a request fails and provide an actionable recovery path.
- Respect required confirmation flows. Prevent accidental duplicate submissions and keep pending feedback aligned with the operation's actual outcome.
- Show success only when the required operation and refresh have completed. If persistence succeeds but refresh fails, explain that outcome and allow refresh recovery without blindly resubmitting the write.
- When a view can issue overlapping requests, use the existing cancellation or stale-response handling so an older response cannot overwrite the user's current context.

## Text and formatting

- Use the app's existing internationalization system. Where translation dictionaries are used, keep all user-facing text there, including accessible labels, validation errors, status messages, notifications, and dialog copy.
- Format displayed dates, times, numbers, and currencies with the active locale and existing formatters. Preserve API date keys, business timezones, and stored units.
- Where the locale can change during use, store message keys or structured events so visible messages update with it.

## Verify the user flow

- Exercise the flow through real routing and application wiring with controlled data. Check persistence after reload for state-changing flows, along with relevant empty, failure, and confirmation states.
- For changed interactions, check keyboard use, focus behavior, and accessible feedback. Check layouts at the viewport sizes supported by the app.
- Cover meaningful user outcomes using the repository's existing component, integration, or end-to-end testing approach; avoid assertions coupled only to internal component structure.
