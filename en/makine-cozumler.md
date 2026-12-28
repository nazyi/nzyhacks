---
layout: default
title: Machine Write-ups
description: "Step-by-step write-ups for Hack The Box, TryHackMe, CyberExam, and DVWA machines."
lang: en
permalink: /en/makine-cozumler
translation_url: /makine-cozumler
---

# Machine Write-ups

{% assign makineler = site.posts | where: "lang", "en" | where: "categories", "makine" | sort: "order" %}
{% include solution-list.html posts=makineler %}
