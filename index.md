---
layout: default
title: Portfolio
---

## À propos {#apropos}

Étudiant en BUT Informatique (parcours développement d'applications), je m'intéresse au développement web et aux infrastructures réseau.

**Je recherche :** [alternance / stage, à préciser]

[Voir mes projets](#projets) · [Me contacter](#contact)

## Projets {#projets}

{% assign projets = site.projets | sort: "ordre" %}
{% for p in projets %}
{% include projet-card.html projet=p %}
{% endfor %}

## À l'université {#universite}

Projets et stages du BUT Informatique. Ils servent de preuves à mes compétences.

<ul class="universite">
{% for u in site.data.universite %}
<li class="reveal"><strong>{{ u.nom }}</strong> <em>{{ u.periode }}{% if u.technos %} · {{ u.technos }}{% endif %}</em><br>{{ u.description }}</li>
{% endfor %}
</ul>

## Compétences {#competences}

Les 6 compétences du BUT Informatique, avec les projets qui les prouvent. [Voir le détail](/competences/)

{% include competences.html detail=false %}

## Contact {#contact}

- **E-mail :** [trystan.deneuve@outlook.com](trystan.deneuve@outlook.com)
- **GitHub :** [github.com/TrystanDeneuve](https://github.com/TrystanDeneuve)
- **LinkedIn :** [trystan-deneuve](https://www.linkedin.com/in/trystan-deneuve-a8aa70257/)
<!-- - **CV :** [Télécharger le CV (PDF)](/assets/cv/CV_Trystan_Deneuve.pdf) -->
