---
layout: page
title: sidequests
permalink: /sidequests/
nav: true
nav_order: 7
_styles: >
  .sidequest-section { margin-bottom: 2.5rem; }
  .sidequest-heading { font-family: Georgia, 'Times New Roman', serif; font-size: 1.4rem; font-weight: 700; margin: 0 0 1rem; }
  .sidequest-label { font-size: 0.95rem; font-weight: 600; margin: 1.25rem 0 0.4rem; }
  .sidequest-section ul { padding-left: 1.2rem; margin-bottom: 0; }
  .sidequest-section li { margin-bottom: 0.35rem; }
  .pretty-things-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 0.65rem; margin: 0.75rem 0 0; }
  .pretty-things-grid img { display: block; width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 0.35rem; }
  @media (max-width: 575px) { .pretty-things-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.5rem; } }
---

<section class="sidequest-section" markdown="1">
<h2 class="sidequest-heading">Bookshelf</h2>

<h3 class="sidequest-label">2026</h3>

- *Sorrow and Bliss* — Meg Mason
- *Hollywood, Ending* — John Green
- *Mother Mary Comes to Me* — Arundhati Roy
- *Railsong* — Rahul Bhattacharya

<h3 class="sidequest-label">All time</h3>

- *A Suitable Boy* — Vikram Seth
- *Half the night is gone* — Amitabh Bagachi
- *Me Before You* — Jojo Moyes
- *The God of Small Things* — Arundhati Roy
</section>

<section class="sidequest-section" markdown="1">
<h2 class="sidequest-heading">Miscellaneous</h2>

- [Quiz]({{ '/assets/pdf/Quiz_compressed.pdf' | relative_url }})
</section>

<section class="sidequest-section">
<h2 class="sidequest-heading">Pretty things</h2>

<div class="pretty-things-grid">
  {% for number in (1..12) %}
    {% if number == 2 %}
      {% assign flower_path = '/assets/img/flower2.jpg' %}
    {% else %}
      {% assign flower_path = '/assets/img/pretty-things/flower' | append: number | append: '.jpg' %}
    {% endif %}
    <img src="{{ flower_path | relative_url }}" alt="Flower photograph {{ number }}" loading="lazy">
  {% endfor %}
</div>
</section>
