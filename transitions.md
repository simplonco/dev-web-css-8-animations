---
title: "✨ Transitions"
description: "Donne vie à tes interfaces et apprends à maîtriser les animations CSS."
parent: "CSS 8 : Animations"
show_toc: true
---

Sais-tu que tu peux faire de l'animation en utilisant du CSS pur ?
Sans avoir à utiliser JavaScript, tu peux rendre ton site web **plus interactif et plus agréable !**

Voyons les différentes méthodes que nous pouvons utiliser !

La première est la plus facile et s'appelle **CSS transition.**
Imaginons que tu aies une image et que tu veuilles l'animer au survol.

Prenons ce code, par exemple :

```css
.dog-img{
	width:200px;
}
.dog-img:hover{
	width:500px;
}
```

{% capture demo1_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <h1>Animate the image on hover</h1>
    <img src="https://placedog.net/800/500" alt="" class="dog-img" />
  </body>
</html>
{% endcapture %}

{% capture demo1_css %}
.dog-img {
  width: 500px;
}
.dog-img:hover {
  width: 550px;
}
{% endcapture %}

{% capture demo1_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo1"
  initial_html=demo1_html
  initial_css=demo1_css
  initial_js=demo1_js
%}

Comme tu peux le voir quand tu survoles l'image, la transition n'est pas vraiment douce, n'est-ce pas ?

Pour donner de la fluidité d'une taille à l'autre, on peut utiliser la transition **CSS**. La transition CSS ressemble à ça :

```css
element{
	transition: <property> <duration> <curve>;
}
```

* Le premier paramètre est la **propriété** que tu veux animer. Dans notre exemple, il s'agit la `width`, mais tu peux aussi utiliser `all` pour animer toutes les propriétés.
* Le second est la **durée** de l'animation
* Et le dernier est la **courbe de détente** (ton élément pourrait accélérer ou décélérer ou se déplacer à vitesse constante)

![Easing curves](images/easing-curves.gif)
Source: [https://support.animaapp.com/en/articles/2601206-animation-easing-curve-explained](https://support.animaapp.com/en/articles/2601206-animation-easing-curve-explained#:~:text=Ease%2DIn%3A%20Causes%20the%20animation,fast%20middle%2C%20and%20slow%20end)

**🔬 Expérimente**

Essaie d'ajouter une transition sur le code suivant

{% capture demo2_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="style.css" />
  </head>

  <body>
    <h1>Animate the image on hover</h1>
    <img src="https://placedog.net/800/500" alt="" class="dog-img" />
  </body>
</html>
{% endcapture %}

{% capture demo2_css %}
.dog-img {
  width: 500px;
}
.dog-img:hover {
  width: 550px;
}
{% endcapture %}

{% capture demo2_js %}
import "./style.css";
{% endcapture %}

{% include playground.html
  id="demo2"
  initial_html=demo2_html
  initial_css=demo2_css
  initial_js=demo2_js
%}

**CSS Transition - HTMLDog**

Description de la ressource

[Lien vers la ressource](https://www.htmldog.com/guides/css/advanced/transitions/)
{:.alert-info}
