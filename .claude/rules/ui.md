---
paths:
  - "**/*.{tsx,jsx,vue,svelte,astro,html,css,scss,xaml,dart}"
  - "**/{components,screens,ui}/**"
---

# UI

- Follow the existing design system and tokens.
- Use tokens instead of hard-coded colors, sizes, and spacing. Add a missing token before using the value.
- Use controls suited to the target platform. Give them accessible names, support the expected input methods, and keep focus visible.
- Keep content usable at the supported screen sizes and text directions.
- Cover the relevant loading, empty, success, and failure states. Make errors actionable and keep user input when an action can be retried.
- Run the app and exercise the affected flow when the environment permits. Check the screen sizes, themes, date and time zone behavior, and states that apply.
- End a UI report with the screens and states the owner should look at, and name what you did not see.
