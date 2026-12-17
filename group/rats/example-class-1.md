---
title: RATS WG - Example Class 1 Attester
description: ''
published: true
date: '2026-07-22T06:28:00.622Z'
tags: []
editor: markdown
dateCreated: '2026-07-22T06:27:59.276Z'
---

This is part of the [RATS Atomic Composite](atomic-composites) visual language.

~~~ aasvg
    -+- API
     |
 .---+-----.
 | TE: A   |      .---------------.
 +---------+----->| Binding=?     |
 | AK: LAK |      '-+-----------+-'
 '---------'        |           |
                 .--+------. .--+-------.
                 | TE: B   | | TE: C    |
                 +---------+ +----------+
                 | AK: BK  | | AK: CK   |
                 '---------' '----------'
~~~
![Example Class 1 - Attester](class-1-example.svg "Class 1 Example")

Notes:

1. A seems to have both lead and "normal" attester functionality
2. Binding between collection entries is unspecified
3. Is it CMW signed or not?

Questions:

1. scope of LAK: the signing key over the collection CMW, or signing key over Target A, or both?

