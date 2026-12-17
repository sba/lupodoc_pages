---
title: Buchhaltung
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

# Buchhaltung

Der Tagesabschluss mit Tagesjournal, Mahnungen und Datensicherung wird in der Hauptübersicht mit **Tag abschliessen** gestartet und ist unter [LUPO beenden](/start/beenden) beschrieben. Das Speichern des Tagesjournals selbst steht unter [Tagesjournal speichern](/buchhaltung/tagesjournal-speichern).

{% for p in page.collection %}
<a href="{{p.url}}"><h5>{{ p.title }}</h5></a>
{% endfor %}
