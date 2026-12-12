+++
title = "{{ replace .Name "-" " " | title }}"
date = {{ .Date }}
draft = false

# Uncomment to auto-expire this note (Hugo stops building it after this date).
# expiryDate = 2026-01-31
#
# Uncomment to keep it after the section-wide expiry policy changes:
# publishDate = {{ .Date }}

# Inherited from content/notes/_index.md cascade, repeated for clarity.
[build]
  list = "never"
  render = "always"

[sitemap]
  disable = true

[params]
  noindex = true
  excludeSearch = true
+++

<!-- Unlisted, temporary note. Share the direct link only. -->
