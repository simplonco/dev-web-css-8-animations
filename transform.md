---
title: "⚒️ Transform"
description: "Donne vie à tes interfaces et apprends à maîtriser les animations CSS."
parent: "CSS 8 : Animations"
show_toc: true
---

La propriété `transform` permet de manipuler un élément en l'inclinant, en le faisant tourner, en le déplaçant ou en le mettant à l'échelle.

![Transform possibilities](images/transform-possibilities.png)
Source: [https://www.htmldog.com/guides/css/advanced/transformations/](https://www.htmldog.com/guides/css/advanced/transformations/)

### Rotation

Pour appliquer une rotation sur un élément tu peux utiliser la fonction `rotate` :

```css
transform: rotate(10deg);
```

### Mise à l'échelle

Tu peux changer l'échelle en utilisant la fonction `scale` dans une transformation CSS :

```css
transform: scale(1.5);
```

### Déplacer

Tu peux déplacer un élément horizontalement et verticalement en utilisant `translate`. C'est utile quand tu veux faire bouger tes éléments :

```css
transform : translate(200px,200px) ;
```

### Incliner

La fonction `skew` permet d'incliner l'élément :

```css
transform: skew(20deg,10deg);
```

### Combiner plusieurs transformations

Tu peux combiner plusieurs propriétés en une seule fois dans ta transformation :

```css
transform: rotate(10deg) scale(1.5);
```

Pour une utilisation plus avancée, les transformations 3D existent aussi et peuvent permettre des animations plus complexes et esthétiques. Si tu as le temps, tu peux consulter ces deux ressources optionnelles :

**CSS 3D Transforms - Perspective**

Description de la ressource

[Lien vers la ressource](https://3dtransforms.desandro.com/perspective)
{:.alert-info}

**CSS 3D Transforms functions**

Description de la ressource

[Lien vers la ressource](https://3dtransforms.desandro.com/3d-transform-functions)
{:.alert-info}

## 🔬 Expérimente


C'est ton tour maintenant ! Essaie de combiner les transitions CSS et les transformations CSS pour créer des animations au survol sur les éléments suivants :

{% capture demo3_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <h1>Animate the images on hover</h1>

    <h2>Rotation 20 deg</h2>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-1"
      class="dog-img"
    />

    <h2>Scale 2</h2>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-2"
      class="dog-img"
    />

    <h2>Translate 200px 200px</h2>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-3"
      class="dog-img"
    />

    <h2>skew 20deg 10deg</h2>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-4"
      class="dog-img"
    />

    <h2>Rotate 20 deg translate 100px 50px</h2>
    <img
      src="https://picsum.photos/id/1025/200/200"
      alt=""
      id="dog-img-5"
      class="dog-img"
    />
  </body>
</html>
{% endcapture %}

{% capture demo3_css %}
/* TODO */
{% endcapture %}

{% capture demo3_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo3"
  initial_html=demo3_html
  initial_css=demo3_css
  initial_js=demo3_js
%}

Les transitions CSS sont souvent utilisées avec `:hover` mais elles peuvent être utilisées avec d'autres pseudo-classes, comme `:focus`, `:target`, `:checked`, etc.
