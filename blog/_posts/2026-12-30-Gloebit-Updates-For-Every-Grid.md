---
layout: post
title: "Gloebit Updates for Every Grid, Faster Payments, and a New Transaction History"
description: "Every OpenSim grid can now get the latest Gloebit security update, including grids on OpenSim 0.9.2.2. In-world payments are faster, and the transaction history page has been rebuilt."
keywords: "Gloebit, Digital Currency, Virtual Currency, FinTech, OpenSim, OpenSimulator, OpenSim 0.9.2.2, OpenSim-NGC, security update, transaction history"
primary_image:
  loc: internal_blog
  url: "OpenSim-Gloebit-Money-Module-Addon-Beta.png"
  width: 600
  height: 315
no_sections: true
author_handle: colosi
author:
  name: Christopher M. Colosi
  uri: https://www.linkedin.com/in/christophercolosi
published: true
tags: [OpenSim, Digital Currency, FinTech, Payments]
use_excerpt_separator: true
hashtags: [OpenSim, Gloebit, FinTech]
twitter_text: "Every OpenSim grid can now get the latest Gloebit security update, including OpenSim 0.9.2.2. Plus faster payments and a rebuilt transaction history. #OpenSim"
disqus:
  enabled: true
  uniqueID: "GloebitUpdatesForEveryGrid2026"
page_css: /stylesheets/post.css
page_type: blog_post
contains_social_buttons: true
---
{% if page.primary_image.loc == "external" %}"
  {% assign myPrimaryImageURL = primary_image.url %}
{% elsif page.primary_image.loc == "internal_site" %}
  {% capture myPrimaryImageURL %}{{ site.url }}{{ site.imagepath }}/{{ page.primary_image.url }}{% endcapture %}
{% elsif page.primary_image.loc == "internal_blog" %}
  {% capture myPrimaryImageURL %}{{ site.url }}{{ site.blogpath }}{{ site.imagepath }}/{{ page.primary_image.url }}{% endcapture %}
{% endif %}

Every OpenSim grid can now get the latest Gloebit security update, including grids on OpenSim 0.9.2.2. In-world payments are faster again, and the transaction history page has been rebuilt.

![Gloebit Money Module]({{ myPrimaryImageURL }} "Gloebit updates for every grid")

<!--end_excerpt-->

Hypergrid Business covered these changes this week: [Gloebit speeds up payments and urges grids to install security fix](https://www.hypergridbusiness.com/2026/12/gloebit-speeds-up-payments-and-urges-grids-to-install-security-fix/). Thank you to Maria Korolov for the story.

## An update for every grid ##

The [October security update](/blog/Gloebit-Money-Module-Build-89-Security-Update/) is now available for every grid running Gloebit:

* **OpenSim 0.9.3 or later:** get the latest build from the [downloads page](/opensim/downloads/).
* **OpenSim 0.9.2.2:** there's now a build for OpenSim 0.9.2.2 with the same security update, in the OpenSim 0.9.2 section of the [downloads page](/opensim/downloads/).
* **OpenSim-NGC:** OpenSim-NGC includes its own copy of the Gloebit module, and it has the fix from OpenSim-NGC (Tranquillity) 1.1 on. If your grid runs an older OpenSim-NGC, upgrade OpenSim-NGC itself.

If you run a grid, please upgrade. Your Gloebit settings and linked avatars carry over.

## Faster in-world payments ##

In November, in-world payments went from 20 seconds or more down to a couple of seconds. We kept going: a typical payment between residents now finishes in about a second, and almost all of them in under two seconds. Nothing changes in how you pay.

## A new transaction history ##

The [transaction history page](https://www.gloebit.com/transaction-history/) has been rebuilt and loads much faster, even for accounts with years of activity. You can also export your history as a CSV file. If you haven't looked at your Gloebit history in a while, take a look.

## Questions? ##

If something doesn't work after an upgrade, please [open an issue](https://github.com/gloebit/opensim-moneymodule-gloebit/issues) or reach us from the [Contact Us](https://www.gloebit.com/contact-us/) page.
