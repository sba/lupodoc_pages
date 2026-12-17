---
title: Einstellungen
taxonomy:
    category:
        - docs
child_type: docs
process:
    markdown: true
    twig: true
content:
    items: '@self.children'
    pagination: true   
---

# Einstellungen

Die Einstellungen werden mit **Übersicht → Einstellungen** geöffnet. Dort befindet sich auch der Eintrag **Übungsversion**; er ist im Kapitel Start unter [Übungsversion](/start/uebungsversion) beschrieben.

{% for p in page.collection %}
<a href="{{p.url}}"><h5>{{ p.title }}</h5></a>
{% endfor %}
