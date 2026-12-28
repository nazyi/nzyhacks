---
layout: default
title: Modül Çözümleri
description: "Cisco Ethical Hacker kursunun modül modül Türkçe notları ve lab çözümleri."
translation_url: /en/modul-cozumler
---

# Modül Çözümleri

{% assign moduller = site.posts | where: "lang", "tr" | where: "categories", "modul" | sort: "order" %}
{% include solution-list.html posts=moduller %}
