+++
title = "Notes"

# Section index is never rendered or listed.
[build]
  render = "never"
  list = "never"

[sitemap]
  disable = true

# Everything below cascades to notes in this section: unlisted, unindexed.
[[cascade]]
  [cascade.build]
    list = "never"
  [cascade.sitemap]
    disable = true
  [cascade.params]
    noindex = true
    excludeSearch = true
+++
