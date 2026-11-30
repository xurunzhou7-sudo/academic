---
title: 'Experience'
date: 2023-10-24
type: landing

design:
  spacing: '5rem'

sections:
  - block: collection
    id: essays
    content:
      title: Essays
      filters:
        folders: [essays]
    design:
      view: article-grid
      columns: 2
  - block: collection
    id: pictures
    content:
      title: Pictures
      filters:
        folders: [pictures]
    design:
      view: article-grid
      columns: 3
      show_date: false
      show_read_time: false
  - block: collection
    id: conferences
    content:
      title: Conferences
      filters:
        folders: [conferences]
    design:
      view: article-grid
      columns: 2
      show_read_time: false
---
