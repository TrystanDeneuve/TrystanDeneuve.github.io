---
title: SAOE — Système d’Affectation Optimisée des Étudiant(e)s
resume: Application web de modélisation de salles d’examen et de génération automatique de plans de placement optimisés.
ordre: 2
tags: [Java, JavaScript, TypeScript, Timefold, React]
competences: [C1, C2, C5, C6]
# demo: https://...
depot: https://github.com/SticksOnTheBeach/SAOE
# image: /assets/img/projet-1/capture.png
court: "SAOE"
---

## Contexte

Projet réalisé en équipe de 5 dans le cadre de la deuxième année de BUT Informatique à l’IUT du Limousin. L’application permet d’importer des promotions d’étudiants, de modéliser la configuration des salles (types de places, disposition) et de générer automatiquement des plans de placement pour les évaluations.

## Ma contribution

**Gestion de projet :** Coordination d'une équipe de 5 développeurs (planification des sprints, répartition des tâches via les Issues GitHub, suivi de l'avancement et organisation des revues de code).  

**Développement Backend :** Conception de l'architecture sous Spring Boot (modélisation des entités Room, Seat, Student, Promo et création des API REST) et paramétrage du solveur Timefold pour calculer les contraintes d'affectation des étudiants. Développement du Backend, principalement des paramètres afin que l'algorithme de timefold calcule les contraintes. 

## Difficultés et solutions

**Coordination technique et intégration :** Assurer la cohérence entre le développement du solveur Backend et l'interface Frontend React/TypeScript au sein de l'équipe. Nous avons mis en place un découpage clair des branches Git, des contrats d'API définis en amont et des points réguliers pour débloquer les dépendances entre tâches.