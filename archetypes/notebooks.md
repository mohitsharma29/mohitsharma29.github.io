---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
description: ""     # one line, shown in the index
date: {{ .Date }}   # planted; "last tended" comes from git
stage: seedling     # seedling | budding | evergreen
confidence: ""      # e.g. certain, likely, guessing
importance: 0       # 1-10; 0 hides it
tags: []
related: []         # file names of other notebooks, without .md
draft: false
---

<!-- Add notes under Log as "### YYYY-MM-DD: Title", newest first.
     Optional sections, once there is something to say: "## Current understanding" above Log, "## Reading" below it.
     Link other notebooks as [text](/notebooks/file-name/) so backlinks work.
     Tag individual claims with the ep shortcode: certain, likely or guessing. -->

## Log

### {{ now.Format "2006-01-02" }}: Planted
