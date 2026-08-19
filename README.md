---
title: "CSS 8 : Animations"
description: "Donne vie à tes interfaces et apprends à maîtriser les animations CSS."
show_toc: true
---

# Objectifs
* Comment utiliser la **transition CSS**
* Transformer les boîtes avec la propriété **transform**
* Comment utiliser les **animations CSS**
* Respecter les recommandations A11Y (Accessibility)

## Introduction

Dans le passé, faire des animations sur un site web nécessitait l'utilisation de JavaScript en utilisant la manipulation du DOM.
Aujourd'hui, il est possible de **faire des animations en CSS**, qui sont **plus légères** et **plus faciles** à réaliser.

Dans cette ressource, tu apprendras **ce que sont les animations en CSS** et **comment les utiliser.**

## Accès au contenu

- [✨ Transitions](transitions)
- [⚒️ Transform](transform)
- [🎭 Animations](animations)
- [🦾 Accessibilité](accessibilite)

## 📝 Quiz

Vérifie les notions abordées dans cette ressource !

{% capture quiz_data %}
[
  {
    "question": "Quels sont les 3 paramètres de la propriété CSS `transition` ?",
    "options": [
      "propriété, durée, courbe de détente",
      "nom, largeur, couleur",
      "début, milieu, fin",
      "vitesse, accélération, direction"
    ],
    "correct": 0
  },
  {
    "question": "Quelle propriété CSS permet de déplacer un élément de 100px horizontalement et 50px verticalement ?",
    "options": [
      "transform: move(100px, 50px);",
      "transform: translate(100px, 50px);",
      "transform: shift(100px, 50px);",
      "transform: position(100px, 50px);"
    ],
    "correct": 1
  },
  {
    "question": "Quelles sont les valeurs possibles pour la propriété `animation-iteration-count` ?",
    "options": [
      "uniquement un nombre entier positif",
      "un nombre ou le mot-clé `infinite`",
      "uniquement `infinite` ou `once`",
      "un pourcentage entre 0 et 100"
    ],
    "correct": 1
  },
  {
    "question": "Dans `@keyframes`, que représentent les pourcentages (0%, 50%, 100%) ?",
    "options": [
      "la vitesse de l'animation à chaque étape",
      "le pourcentage d'avancement de l'animation",
      "la taille de l'élément animé",
      "le délai avant chaque étape"
    ],
    "correct": 1
  },
  {
    "question": "Quelle media query permet de désactiver les animations pour les utilisateurs qui le souhaitent ?",
    "options": [
      "@media (animation: disabled)",
      "@media (prefers-animation: none)",
      "@media (prefers-reduced-motion: reduce)",
      "@media (reduce-motion: true)"
    ],
    "correct": 2
  },
  {
    "question": "Quelle fonction de `transform` permet d'incliner un élément ?",
    "options": [
      "rotate()",
      "skew()",
      "scale()",
      "translate()"
    ],
    "correct": 1
  },
  {
    "question": "Selon le critère 13.8 du RGAA, quelle est la durée maximale qu'un contenu en mouvement peut avoir sans nécessiter de contrôle utilisateur ?",
    "options": [
      "3 secondes",
      "5 secondes",
      "10 secondes",
      "Pas de durée maximale"
    ],
    "correct": 1
  },
  {
    "question": "Pour créer une animation complexe avec des étapes intermédiaires, comment doit-on écrire les `@keyframes` ?",
    "options": [
      "En utilisant uniquement `from` et `to`",
      "En utilisant des pourcentages (0%, 25%, 50%, 75%, 100%)",
      "En utilisant des noms d'étapes personnalisés",
      "En utilisant des variables CSS"
    ],
    "correct": 1
  },
  {
    "question": "Peut-on combiner plusieurs fonctions de `transform` en une seule déclaration ?",
    "options": [
      "Non, une seule fonction de transformation est autorisée",
      "Oui, en les séparant par des virgules",
      "Oui, en les séparant par des espaces",
      "Oui, mais uniquement en 3D"
    ],
    "correct": 2
  },
  {
    "question": "Quelle est la différence principale entre une transition CSS et une animation CSS ?",
    "options": [
      "La transition est plus rapide que l'animation",
      "L'animation peut être lancée automatiquement sans interaction utilisateur, contrairement à la transition",
      "La transition utilise @keyframes, l'animation non",
      "Il n'y a aucune différence, ce sont deux noms pour la même chose"
    ],
    "correct": 1
  }
]
{% endcapture %}
{% include quiz.html data=quiz_data %}

