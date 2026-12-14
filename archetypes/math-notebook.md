---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
description: ""     # one line, shown in the index (plain text, no maths)
date: {{ .Date }}   # planted; "last tended" comes from git
stage: seedling     # seedling | budding | evergreen
confidence: ""      # e.g. certain, likely, guessing
importance: 0       # 1-10; 0 hides it
tags: ["math"]
requires: []        # notebooks this one builds on: file names, without .md
related: []
toc: true           # contents box listing the "## " chapters
draft: false
---

<!-- One "## " heading per chapter. Inside a chapter, roughly in this order:

       > [!prototype]             the one example to keep in mind for the chapter
       > [!definition] Name       precise statement
       > [!example] Name          more examples than theorems
       > [!theorem] Name          precise statement (also lemma, proposition, corollary)
       > [!proof]                 folded until clicked; "[!proof]+" starts open
       > [!moral]                 the takeaway in a sentence
       > [!question]              a quick check, with "> [!solution]" (folded) under it
       > [!problem]               harder ones, at the end of the chapter

     Maths: $inline$ and $$display$$. Put multi-line maths inside $$ ... $$ using
     \begin{aligned}, or \begin{align} for numbered lines. \label and \ref do not
     work: name an equation with \tag{...} and refer to it in words.
     Shortcuts such as \R are in data/mathmacros.yml. A literal dollar sign is \$.
     Link to a titled box with [text](#theorem-name). -->

A paragraph on what this topic is about and why I care.

## First chapter

> [!prototype]
> ...

## Log

### {{ now.Format "2006-01-02" }}: Planted

## Reading
