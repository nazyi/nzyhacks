---
layout: default
title: Dokümantasyon
description: "JumpCloud ve Trend Micro Vision One için adım adım kurulum, kullanım ve sorun giderme notları."
translation_url: /en/dokumantasyon
---

# Dokümantasyon

Kurumsal araçlarla ilgili kurulum, yapılandırma ve kullanım notlarımı bu sayfada topluyorum.

{% assign dokumanlar = site.posts | where: "lang", "tr" | where: "categories", "dokumantasyon" | sort: "order" %}

{% if dokumanlar.size == 0 %}
<p>Yakında JumpCloud ve Trend Micro üzerine yazılar burada olacak. 🌸</p>
{% else %}
{% assign gruplar = dokumanlar | group_by: "tool" %}
{% assign grup_isimleri = gruplar | map: "name" %}
<div class="doc-tabs">
  <div class="doc-tab-buttons">
    {% for grup in gruplar %}
      <button type="button" class="doc-tab-btn{% if forloop.first %} active{% endif %}" data-tab="doc-tab-{{ grup.name | slugify }}">{{ grup.name }}</button>
    {% endfor %}
    {% unless grup_isimleri contains "Trend Micro" %}
      <button type="button" class="doc-tab-btn" data-tab="doc-tab-trend-micro">Trend Micro</button>
    {% endunless %}
  </div>
  <div class="doc-tab-content">
    {% for grup in gruplar %}
      {% assign tool_slug = grup.name | slugify %}
      <div class="doc-tab-panel{% if forloop.first %} active{% endif %}" id="doc-tab-{{ tool_slug }}">
        {% assign walkthrough_items = grup.items | where_exp: "item", "item.doc_type != 'troubleshooting'" | where_exp: "item", "item.doc_type != 'guide'" %}
        {% assign guide_items = grup.items | where: "doc_type", "guide" %}
        {% assign show_guides = false %}
        {% if guide_items.size > 0 or grup.name == "JumpCloud" %}{% assign show_guides = true %}{% endif %}
        {% assign troubleshooting_items = grup.items | where: "doc_type", "troubleshooting" %}
        {% if troubleshooting_items.size > 0 or show_guides %}
          <div class="doc-tabs doc-tabs-sub">
            <div class="doc-tab-buttons">
              <button type="button" class="doc-tab-btn active" data-tab="doc-subtab-{{ tool_slug }}-walkthrough">{% if grup.name == "JumpCloud" %}Core Eğitimi{% else %}Dokümantasyon{% endif %}</button>
              {% if show_guides %}
              <button type="button" class="doc-tab-btn" data-tab="doc-subtab-{{ tool_slug }}-guide">Rehberler</button>
              {% endif %}
              {% if troubleshooting_items.size > 0 %}
              <button type="button" class="doc-tab-btn" data-tab="doc-subtab-{{ tool_slug }}-troubleshooting">Sorun Giderme</button>
              {% endif %}
            </div>
            <div class="doc-tab-content">
              <div class="doc-tab-panel active" id="doc-subtab-{{ tool_slug }}-walkthrough">
                {% include solution-list.html posts=walkthrough_items %}
              </div>
              {% if show_guides %}
              <div class="doc-tab-panel" id="doc-subtab-{{ tool_slug }}-guide">
                {% if guide_items.size > 0 %}
                {% include solution-list.html posts=guide_items %}
                {% else %}
                <p>Yakında JumpCloud rehberleri burada olacak. 🌸</p>
                {% endif %}
              </div>
              {% endif %}
              {% if troubleshooting_items.size > 0 %}
              <div class="doc-tab-panel" id="doc-subtab-{{ tool_slug }}-troubleshooting">
                {% include solution-list.html posts=troubleshooting_items %}
              </div>
              {% endif %}
            </div>
          </div>
        {% else %}
          {% include solution-list.html posts=walkthrough_items %}
        {% endif %}
      </div>
    {% endfor %}
    {% unless grup_isimleri contains "Trend Micro" %}
      <div class="doc-tab-panel" id="doc-tab-trend-micro">
        <p>Yakında Trend Micro üzerine yazılar burada olacak. 🌸</p>
      </div>
    {% endunless %}
  </div>
</div>
{% endif %}
