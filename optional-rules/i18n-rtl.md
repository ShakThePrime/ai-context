---
paths:
  - "**/*.{tsx,jsx,vue,svelte,astro,html,css,scss,xaml,dart,kt,swift}"
  - "**/{i18n,locales,lang}/**"
---

# Translated and right-to-left interfaces

These rules add to `ui.md`.

- Read every user-facing string from the project's translation files. Do not write it inline.
- Follow the project's tone and punctuation for each language.
- Use logical start and end properties instead of left and right. Mirror directional icons.
- Check long translated text, mixed-direction content, and a device set to another language.
- Format numbers and dates through the locale utilities.
