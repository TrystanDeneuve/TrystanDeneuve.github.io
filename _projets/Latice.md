---
title: Latice
resume: "Adaptation numérique du jeu de plateau stratégique Latice, développée en Java et JavaFX au sein d'une équipe de 4."
ordre: 1
tags: [Java, JavaFX, Maven, JUnit]
competences: [C1, C6]
# demo: https://...
depot: https://github.com/TrystanDeneuve/projet1
# image: /assets/img/projet-1/capture.png
---

## Contexte

SAÉ réalisée en équipe de 4 dans le cadre de la première année de BUT Informatique à l'IUT du Limousin. L'objectif était de concevoir et développer une version jouable du jeu de société Latice, en partant de la modélisation UML (diagramme de classes) jusqu'à la réalisation d'une interface graphique interactive complète, d'abord validée en mode console puis portée sous JavaFX.

## Ma contribution

**Conception et développement de l'interface graphique (JavaFX) :** Réalisation de l'application visuelle (LaticeJavaFXApplication, View) incluant l'affichage dynamique du plateau de jeu, des cases spéciales (Soleil, Lune, Mer), des chevalets de tuiles des joueurs et des interactions graphiques.   

**Navigation et ergonomie :** Création d'une scène dédiée à l'affichage des règles du jeu (RulesScene) et intégration des ressources visuelles (tuiles par formes et couleurs, arrière-plans).   

**Architecture et travail collaboratif :** Respect de la séparation entre la logique métier (Model / Referee) et l'affichage (View) pour permettre un développement parallèle fluide au sein de l'équipe de 4. 

## Difficultés et solutions

Synchronisation entre le moteur de règles et l'interface JavaFX : La principale difficulté a été de relier les actions graphiques du joueur (sélection et pose d'une tuile sur la grille) aux validations de l'arbitre (Referee) sans mélanger la logique métier et le code d'affichage. Nous avons résolu ce problème en structurant strictement le code autour d'une architecture Modèle-Vue : la vue interroge le modèle pour vérifier la validité d'un coup, puis rafraîchit l'état visuel du plateau et des scores.
