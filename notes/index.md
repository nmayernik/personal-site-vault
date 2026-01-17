---
title: Notes
layout: base.njk
permalink: /notes/
---

# Notes

{% for note in collections.notes %}
{% if note.url != "/notes/" %}
- [{{ note.data.title }}]({{ note.url }})
{% endif %}
{% endfor %}
