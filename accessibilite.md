---
title: "🦾 Accessibilité"
description: "Donne vie à tes interfaces et apprends à maîtriser les animations CSS."
parent: "CSS 8 : Animations"
show_toc: true
---

Comme cela est précisé dans le [RGAA (Référentiel général d'amélioration de l'accessibilité)](https://accessibilite.numerique.gouv.fr/), les transitions et animations doivent être manipulées avec beaucoup de précaution. Le risque étant de rendre une partie du contenu inaccessible aux utilisateurs souffrant de troubles de la vue ou de l'attention.

Voici ce qui est indiqué au [critère 13.8 du RGAA](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#13.8) :

> **Dans chaque page web, chaque contenu en mouvement déclenché automatiquement, vérifie-t-il une de ces conditions ?**
> - La durée du mouvement est inférieure ou égale à 5 secondes ;
> - L'utilisateur peut arrêter et relancer le mouvement ;
> - L'utilisateur peut afficher et masquer le contenu en mouvement ;
> - L'utilisateur peut afficher la totalité de l'information sans le mouvement.


Comme dans de nombreux cas concernant l'accessibilité numérique, une méthode pour répondre à ces critères de test repose sur une fonctionnalité native des navigateurs et des systèmes d'exploitation.
Le media query `prefers-reduced-motion` va permettre d'activer ou non l'animation en fonction des réglages de l'utilisateur (via l'OS généralement).

Dans l'exemple précédent, le balancement du vinyl pourra être désactivé selon les préférences de l'utilisateur, le cas échéant, grâce à ces quelques lignes de code :

```css
@media (prefers-reduced-motion: reduce) {
  #vinyl-img {
    animation: none;
  }
}
```

Tu trouveras plus d'explications sur la _media query_ `prefers-reduced-motion` en lisant la documentation MDN : https://developer.mozilla.org/fr/docs/Web/CSS/@media/prefers-reduced-motion


Pour tester un tel réglage :
- **Chromium** (Chrome, Edge, Brave…) : **Dev tools > More tools > Rendering**

![Simuler la fonctionnalité CSS prefers-reduce-motion](images/prefers-reduced-motion-chromium.png)

- **Firefox** :
  1. Taper `about:config` dans la barre d'adresse.
  2. Chercher `ui.prefersReducedMotion`.
  3. Régler la valeur sur `1` pour activer reduce.
- **Safari** : Utiliser la configuration de macOS et iOS.

{:.alert-info}

## Résumé

* Tu peux utiliser les **animations CSS** pour animer les éléments de ton site
* Tu peux utiliser **CSS transform** pour changer la manière dont est rendu un élément (modification de l'échelle, de l'inclinaison, etc)
* Il y a deux façons d'animer les éléments : **Transition ou Animation**
* Reste vigilant en évitant les animations ou effets de flash qui rendraient l'interface inaccessible et pense à prendre en compte les réglages de l'utilisateur avec le _media query_ `prefers-reduced-motion`
