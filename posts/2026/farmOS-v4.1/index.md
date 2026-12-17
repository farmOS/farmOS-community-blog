---
title: farmOS v4.1
date: 2026-12-16
author: Michael Stenta
slug: 2026/farmOS-v4.1
categories:
  - newsletter
---

# farmOS v4.1

We are excited to announce the first release of
[farmOS v4.1](https://github.com/farmOS/farmOS/releases/tag/4.1.0)!

farmOS v4.1 includes a number of new features, improvements, and bug fixes.
Below is a summary of the highlights. For a complete list of changes, see the
[v4.1 Changelog](https://github.com/farmOS/farmOS/blob/4.1.0/CHANGELOG.md).

## New features

### Action buttons

![farmOS action buttons](./action-buttons.png)

farmOS v4.1 improves the "action buttons" that are available on individual
records (assets, logs, plans, etc).

Previously, some actions could only be performed using the "bulk actions"
form. For example, if you wanted to clone a single log, you couldn't do that
from the log itself. You had to find it in a list of other logs, click the
checkbox next to it, and select "Clone" from the "Action" dropdown.

Now, you can clone a single log (among other common actions) directly from the
log itself! The same is true for assets, plans, and organizations. Fewer
clicks, and buttons where you expect them! What's not to love?

If you have built your own custom actions, you can "opt-in" to showing them
as buttons by adding a simple hook to your module.

More details (with before and after screenshots of different record types):
[Show entity action buttons on canonical entity pages as action links #1092](https://github.com/farmOS/farmOS/pull/1092)

### Asset categories

If you enjoy using "Log categories" to organize your logs in farmOS, now you
can do the same thing with assets! A new "Asset categories" vocabulary has been
added for categorizing plants, animals, equipment, etc.

It works exactly the same as log categories. Asset categories can be shared
across asset types (plants and animals can be in the same category), and
multiple categories can be applied to a single asset.

This opens up a new world of organizational possibilities! We'd love to hear
how this addition to the [standard data model](https://farmOS.org/model) gets
used. [Share your ideas](https://farmOS.discourse.group) with the community!

More details:
[Add an asset category field #1057](https://github.com/farmOS/farmOS/pull/1057)

### Bulk abandon logs

Do you have a bunch of "pending" logs from last year that you never got around
to completing, but can't bring yourself to delete? Now you can abandon them
all! 🥳

farmOS v4.0
[added a new "abandoned" status](https://farmos.org/blog/2026/farmOS-v4-and-v3.5/#abandoned-logs)
to logs, and v4.1 adds an action for abandoning them in bulk, instead of one at
a time. This is a big time saver for all the data hoarders out there.

Thanks [@Fosten](https://github.com/Fosten) for this contribution!

More details:
[Add a bulk action for abandoning logs #1071](https://github.com/farmOS/farmOS/pull/1071)

### Markdown support

Have you ever wanted to add formatting to your records, like **bold text**,
*italics*, or ~~strikethroughs~~? What about links, lists, images, tables,
headings, blockquotes, code, or horizontal rules?

This was possible before, but required writing HTML tags directly in your notes
fields. Yuck!

Now you can use [Markdown](https://en.wikipedia.org/wiki/Markdown) in
notes/descriptions fields! What is Markdown, you ask? It's a simple and
intuitive way of adding
[markup](https://en.wikipedia.org/wiki/Markup_language) without the markup!

For example:

| Syntax | Result |
| ----------- | ----------- |
| `**Make text bold!**` | **Make text bold!** |
| `*Or italic!*` | *Or italic!* | 
| `~~Or strikethrough!~~` | ~~Or strikethrough!~~ |
| `[easy links!](https://example.com)` | [easy links!](https://example.com) |
| ... and more! | |

Here's a cheat-sheet with even more examples (farmOS links to this underneath
each text field, as well, for quick reference):
[markdownguide.org/cheat-sheet](https://www.markdownguide.org/cheat-sheet/)

More details:
[Add support for Markdown in long text fields (asset/log notes, term description, etc) #1072](https://github.com/farmOS/farmOS/pull/1072)

## Thanks

We couldn't have done all of this without the generous support and contributions
of our community!

![farmOS Contributors](https://opencollective.com/farmOS/contributors.svg?width=890&button=false)
![farmOS Backers](https://opencollective.com/farmOS/backers.svg?width=890&button=false)
![farmOS Sponsors](https://opencollective.com/farmOS/sponsors.svg?width=890&button=false)

If you would like to help support the continued development of farmOS and its
community, please consider sponsoring our work:
[farmOS.org/donate](https://farmos.org/donate/)

Thank you! 🎉
