---
title: "🎭 Animations"
description: "Donne vie à tes interfaces et apprends à maîtriser les animations CSS."
parent: "CSS 8 : Animations"
show_toc: true
---

Les animations que nous avons créées en utilisant des transitions CSS sont assez simples, n'est-ce pas ?

Et si nous voulons créer des animations plus complexes ? Ou une animation qui peut être lancée sans interaction avec l'utilisateur.
Et bien bonne nouvelle, c'est possible avec les [animations CSS](https://developer.mozilla.org/fr/docs/Web/CSS/animation) !

Pour créer une animation avec CSS, tu dois utiliser des `@keyframes`.

### Animations simples

Un exemple vaut des milliers d'explications :

```css
@keyframes slideIn {
  from {
    transform: translate(0px, 0px);
  }
  to {
    transform: translate(200px, 0px);
  }
}
```

**From** est l'état de départ de l'élément et **to** est l'état de l'élément souhaité à la fin de l'animation.

Ensuite, pour appliquer l'animation à un élément, tu dois utiliser les propriétés `animation-name` et `animation-duration` :

```css
.my-div{
  animation-name: slideIn;
  animation-duration: 1s;
}
```

Tu peux aussi ajouter une propriété `animation-iteration-count` pour définir **le nombre d'itérations souhaitées**.

```css
animation-iteration-count: infinite; /* boucle infinie */
animation-iteration-count: 3; /* animation jouée 3 fois */
```

Et bien d'autres réglages encore…

### Animations complexes

{% capture demo4_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <h1>CSS animation demo</h1>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-1"
      class="dog-img"
    />
  </body>
</html>
{% endcapture %}

{% capture demo4_css %}
#dog-img-1 {
  animation-name: slideIn;
  animation-duration: 4s;
  animation-iteration-count: infinite;
}

@keyframes slideIn {
  from {
    transform: translate(0px, 0px);
  }
  to {
    transform: translate(200px, 0px);
  }
}
{% endcapture %}

{% capture demo4_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo4"
  initial_html=demo4_html
  initial_css=demo4_css
  initial_js=demo4_js
%}

Dans cet exemple, tu peux voir que lorsque l'animation est terminée, le chien revient à sa place d'origine **sans être animé.**

C'est normal car l'animation **démarre à nouveau**. 

Si nous voulons que le chien revienne à sa position d'origine de manière fluide, nous devons faire une animation plus complexe : 

```css
@keyframes slideIn {
  0% {
    transform: translate(0px, 0px);
  }
  50% {
    transform: translate(200px, 0px);
  }
  100% {
    transform: translate(0px, 0px);
  }
}
```

Ici, **nous utilisons des pourcentages** qui représentent le % d'avancement de l'animation.

Dans cet exemple, l'image commencera à la **position 0**, se déplacera ensuite à la **position 200px** et reviendra à la **position 0** à la fin de l'animation.

Voici le résultat final :

{% capture demo5_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <h1>CSS animation demo</h1>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-1"
      class="dog-img"
    />
  </body>
</html>
{% endcapture %}

{% capture demo5_css %}
#dog-img-1 {
  animation-name: slideIn;
  animation-duration: 4s;
  animation-iteration-count: infinite;
}
@keyframes slideIn {
  0% {
    transform: translate(0px, 0px);
  }
  50% {
    transform: translate(200px, 0px);
  }
  100% {
    transform: translate(0px, 0px);
  }
}
{% endcapture %}

{% capture demo5_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo5"
  initial_html=demo5_html
  initial_css=demo5_css
  initial_js=demo5_js
%}

Tu peux utiliser les pourcentages que tu veux pour personnaliser ton animation :

```css
@keyframes slideIn {
  0% {
    transform: translate(0px, 0px);
  }
  15% {
    transform: translate(0px, 200px);
  }
  50% {
    transform: translate(200px, 0px);
  }
  75% {
    transform: translate(200px, 200px);
  }
  100% {
    transform: translate(0px, 0px);
  }
}
```

{% capture demo6_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <h1>CSS animation demo</h1>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-1"
      class="dog-img"
    />
  </body>
</html>
{% endcapture %}

{% capture demo6_css %}
#dog-img-1 {
  animation-name: slideIn;
  animation-duration: 4s;
  animation-iteration-count: infinite;
}
@keyframes slideIn {
  0% {
    transform: translate(0px, 0px);
  }
  15% {
    transform: translate(0px, 200px);
  }
  50% {
    transform: translate(200px, 0px);
  }
  75% {
    transform: translate(200px, 200px);
  }
  100% {
    transform: translate(0px, 0px);
  }
}
{% endcapture %}

{% capture demo6_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo6"
  initial_html=demo6_html
  initial_css=demo6_css
  initial_js=demo6_js
%}

## 🔬 Expérimente


Essaie de créer une animation en respectant ces consignes :

1. Entre 0 et 50% de l'animation, faire rouler le disque vinyl vers la droite de sorte qu'il tourne d'un demi-tour.
2. Puis revenir à l'état initial de 50 à 100%
3. L'animation doit avoir un effet de balancier, c'est-à-dire une accélération au démarrage et un ralentissement en fin de séquence
4. L'animation doit tourner en boucles de 5 secondes

Aide-toi de la [documentation](https://developer.mozilla.org/fr/docs/Web/CSS/animation) si tu es perdu.

{% capture demo7_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <img src="https://images.unsplash.com/photo-1602848597941-0d3d3a2c1241?q=80&w=200" alt="" id="vinyl-img">
  </body>
</html>
{% endcapture %}

{% capture demo7_css %}
#vinyl-img {
  border-radius: 50%;
  /* your code */
}
{% endcapture %}

{% capture demo7_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo7"
  initial_html=demo7_html
  initial_css=demo7_css
  initial_js=demo7_js
%}
