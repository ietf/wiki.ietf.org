---
title: Contributing to this wiki
description: >-
  This page provides details and guides about how to contribute to this wiki, or
  how to transition content from other wikis.
published: true
date: '2026-12-05T04:15:41.559Z'
tags: []
editor: markdown
dateCreated: '2022-09-21T01:06:42.448Z'
---

# General guidance
This wiki is for the IETF Community - any IETF participant is welcome to edit it.

> [!NOTE]
> This page covers the mechanics of *how* to contribute. When making contributions, please be aware these [guidelines for content on wiki.ietf.org](/guidelines) about *what* to contribute.

To contribute to this wiki you must first log in (**Login** button in the upper right corner) using your [Datatracker](https://datatracker.ietf.org/) credentials. Once you are logged in, you can create or edit pages on this wiki. Only administrators can delete pages, create private pages, and add custom CSS/scripts to pages.

# Basics
## Editing language
All pages are written in the Wiki.js [flavour](https://docs.js.wiki/guide/markdown) of **Markdown**.

Please aim for a consistent style as follows:
1. Start your headings at level 1 (single `#`).
2. Use backticks for code blocks - single backticks for inline and triple backticks for a standalone block.

## Page and path naming convention
Generally, this is one of the following forms: 
```
/group/{{group acronym}}/{{additional structure}}/{{page name}}
/meeting/{{meeting number}}//{{additional structure}}/{{page name}}
```
* The **`{{group acronym}}`** is the same as that assigned by Datatracker. This ensures there are no name collisions and that we use a consistent naming scheme.
* You can optionally add one or more path elements as **`{{additional structure}}`**.
* The **`{{page name}}`** should be reasonably descriptive and consistent with the title that you will later give the page. 

## What pages can be edited
Not all pages can be directly edited, to prevent vandalism. Those that can be directly edited are:

* All pages under `/group/` but not the Group Index itself.
* All pages under `/meeting/` but not the top level meetings page

If you wish to edit a page that is not on the list above, then please do that as a PR on the GitHub repository.

# Step-by-step instructions
## Editing a page
You can edit a page in one of two ways:
1.  By clicking **Edit** button in the top-right corner. If you can't see that button then you are not logged in.
1.  By submitting a pull request against the [GitHub repository](https://github.com/ietf/wiki.ietf.org).

Some online tools ease the initial creation of tables in Markdown ([Table generator](https://www.tablesgenerator.com/markdown_tables); [for copy/paste from spreadsheets](https://tabletomarkdown.com/convert-spreadsheet-to-markdown/)).

TIP: If you are editing a very long page then you can turn off live rendering to speed up page editing, with the split screen icon above the live render.

## Creating a page
To create a page, you use the :mdi:plus-circle-outline: icon in the upper right. If you cannot see it then you are not logged in.

Select the **New Markdown Page** option from the menu.

Enter the title and description for the page and start adding content.

When ready, click the **Create Page** button to save the page. You'll be prompted to provide a path for the page - please see the Page and path naming convention above.

## Adding an asset
If you need to add an image or other asset (PDF) for your wiki, you can do that by either:

- Pasting the image into the editor directly. It will be uploaded upon saving the page.
- Using the File Manager, which is accessible via the :mdi:image-plus-outline: **Insert Assets** icon in the left side of the editor view. From there you can upload assets (or select existing ones). After uploading / selecting the asset, click the **Insert Asset** button.

# Migrating from Trac and other legacy wikis
If you are responsible for content on an existing IETF wiki there are a number of resources available to help transition content from an existing Wiki.

> [!TIP]
> If you are an IETF or IRTF group chair and would like to initial help or additional information about transitioning your group's wiki to this platform, please contact: support@ietf.org.

**Quick start**
1. Group pages are created on a FCFS basis using the path "/group/{{acronym}}"
> [!NOTE]
> If a page doesn't already exist for your group, you can create it by simply navigating to:
> 	``https://wiki.ietf.org/group/{{group acronym}}``
> 
> e.g., the main wiki page for the the [6man Working Group](https://datatracker.ietf.org/group/6man/about/) is at https://wiki.ietf.org/group/6man

2. Subpages for any particular group can be created using the same method as described above.
> [!NOTE]
> When linking to subpage from a group page, you can use the syntax: ``[link text](page_name)``
> e.g. the markdown for linking to the main IDR page at https://wiki.ietf.org/group/idr to the subpage at https://wiki.ietf.org/group/idr/idr-draft-status looks like: ``[idr-draft-status](idr-draft-status)``

3. When the new wiki is ready, you can send email to support@ietf.org for the group wiki to be added to the [index of group wikis](/group) and confirm transition from the old wiki is in place. Please also remember to update your group's "About" page in the IETF Datatracker.

> [!NOTE]
> If you are an IETF or IRTF group chair and would like additional information about transitioning your group's wiki to this platform, please contact: support@ietf.org.

