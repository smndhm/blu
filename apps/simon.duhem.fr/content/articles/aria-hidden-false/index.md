---
tags:
  - posts
  - a11y
title: 'aria-hidden="false", l’enquête'
description: 'J’ai toujours mis aria-hidden="true" sans réfléchir. Un jour, on m’a montré aria-hidden="false". Alors, quand faut-il l’utiliser ? Spoiler : jamais.'
date: 2026-12-12
origin: { title: 24 jours de web, href: https://www.24joursdeweb.fr/2026/aria-hidden-false-enquete }
# Sur le CV, section Conférences et articles
onCv: true
ogImage: og.png
ogImageAlt: '24 jours de web, jour 12 : « aria-hidden="false", l’enquête », par Simon Duhem, sur l’illustration enneigée de l’édition 2026.'
layout: 'layouts/post.njk'
---

Alors je ne sais pas vous, mais moi j’ai toujours mis `aria-hidden="true"` sans trop réfléchir.

Sur une icône, sur l’astérisque d’un champ obligatoire, ou même sur une ancienne modale :

```html
<!-- Une icône -->
<span class="fa fa-blu" aria-hidden="true"></span>

<!-- L’astérisque d’un champ obligatoire -->
<label for="nom">Nom <span aria-hidden="true">*</span></label>
<input id="nom" type="text" required />

<!-- Une ancienne modale -->
<div class="modal" tabindex="-1" aria-hidden="true">…</div>
```

Et j’en passe…

Pour faire simple, cet attribut permet de définir si le contenu d’un élément doit être retiré de l’API (<span lang="en">Application Programming Interface</span>) d’accessibilité, ce qui aura pour conséquence qu’il ne sera pas restitué par les technologies d’assistance.
Je ne vais pas détailler plus que ça, ce n’est pas le but ici. Si besoin, <a href="https://developer.mozilla.org/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden" hreflang="en">la page du MDN (<span lang="en">Mozilla Developer Network</span>)</a> l’explique très bien.

## `aria-hidden="false"`

Et puis un jour, Nico, un collègue, m’a partagé ça, repéré dans le code d’un de nos projets :

![Message de Nico, transcrit ci-dessous.](./1.png)

<details>
<summary>Transcription du message de Nico</summary>

<!-- prettier-ignore -->
```html
<header aria-hidden="false">
  <img src="./blu/blu.png" alt="blu blu">
</header>
```

Visiblement ils veulent vraiment que ce soit restitué.

</details>

Effectivement, on ne pourrait pas être plus clair.

Mais comme, au final, cela ne me semblait avoir aucun sens, je me suis renseigné pour savoir dans quels cas on pouvait en avoir besoin.

## `aria-hidden`

Alors ma première réflexion a été de me demander pourquoi on devait écrire `aria-hidden="true"` et pas juste `aria-hidden`.
On est sur une notion booléenne : oui ou non, on cache ou l’on restitue l’information. La présence ou non de l’attribut devrait suffire. Là, si l’on veut vraiment indiquer la valeur `false`, c’est qu’il doit y avoir une raison.

Un peu comme l’attribut `aria-expanded="false"`.
Je sais que vous l’avez toutes et tous en tête, là. <span role="img" aria-label="visage faisant un clin d’œil">&#x1F609;</span>

## <q>Je ne veux pas que ce contenu soit masqué</q>

Alors, dans quel cas cela peut-il sembler utile de dire <q>je ne veux pas que ce contenu soit masqué</q>, sachant que c’est le comportement par défaut de tous les éléments ?
Sauf le `<dialog>`, ok, je vous vois venir. <span role="img" aria-label="visage avec un léger sourire">&#x1F642;</span>

Première idée : avoir un attribut `aria-hidden="false"` à l’intérieur d’un élément en `aria-hidden="true"` ?

```html
<span aria-hidden="true">
  Contenu non restitué.
  <span aria-hidden="false">Ce contenu est-il restitué ?</span>
</span>
```

Franchement, je n’y crois pas, ça n’a pas trop de sens, mais j’ai testé (dans Chrome et Firefox, avec VoiceOver) et… ce n’est pas ça.

## MDN

Bon, à un moment, il faut aller voir la documentation. Que dit le MDN sur l’utilisation de la valeur `"false"` ? Est-ce qu’elle existe d’ailleurs ?

Alors oui ! Vous avez douté aussi ? <span role="img" aria-label="visage avec un léger sourire">&#x1F642;</span>

Sur <a href="https://developer.mozilla.org/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden" hreflang="en">la page du MDN de <code>aria-hidden</code></a>, on ne retrouve que deux fois la mention de la valeur `false`.

La première :

> <span lang="en">Using `aria-hidden="false"` will not re-expose the element to assistive technology if any of its parents specify `aria-hidden="true"`.</span>

Traduction : <q>Utiliser `aria-hidden="false"` ne réexpose pas l’élément aux technologies d’assistance si l’un de ses parents définit `aria-hidden="true"`.</q>

Oh bah tiens, j’aurais dû commencer par là ! <span role="img" aria-label="visage souriant avec une goutte de sueur">&#x1F605;</span>

La seconde, dans les valeurs possibles :

> <span lang="en">`false`: The element is exposed to the accessibility API as if it was rendered.</span>

Traduction : <q>L’élément est exposé à l’API d’accessibilité comme s’il était rendu.</q>

On va revenir dessus. Parce que dans cette liste de valeurs, que je pensais booléenne, il y en a une troisième !

## `undefined`

`undefined`, qui en plus est la valeur par défaut !

Mais qu’est-ce que cela veut dire, ce `undefined` ? Est-ce que l’on définit un comportement si l’attribut `aria-hidden` n’est pas présent ?

> <span lang="en">`undefined` (default): The element’s hidden state is determined by the user agent based on whether it is rendered.</span>

Traduction : <q>L’état masqué de l’élément est déterminé par l’agent utilisateur selon qu’il est rendu ou non.</q>

Alors je ne sais pas vous, mais perso, à ce moment-là, je ne comprends plus grand-chose. Moi qui pensais trouver un exemple clair d’utilisation de l’attribut `aria-hidden="false"`. <span role="img" aria-label="tête à l’envers">&#x1F643;</span>

## `aria-hidden="undefined"`

Ne comprenant pas ce `undefined`, je suis allé voir ce qui se disait sur <a href="https://developer.mozilla.org/docs/Web/API/Element/ariaHidden" hreflang="en">la propriété JavaScript <code>ariaHidden</code></a> et là, je me rends compte que la valeur n’est pas `undefined` mais `"undefined"`, la chaîne de caractères.
Comme `"true"` et `"false"` finalement. Soit `aria-hidden="undefined"` !

<span lang="en">Okay</span>…

Si je reprends la définition, l’agent utilisateur décide seul, selon que l’élément est rendu ou non :

```html
<!-- Rendu : restitué -->
<span aria-hidden="undefined">Blu</span>

<!-- Non rendu : non restitué -->
<span aria-hidden="undefined" style="display:none">Blu</span>
```

Autrement dit, exactement ce qu’il se passe quand on ne met pas d’attribut du tout. Écrire `aria-hidden="undefined"`, c’est écrire explicitement… la valeur par défaut.

Bon, sinon, dans les exemples de `ariaHidden`, on y voit un cas où l’on passe de `"true"` à `"false"`. Pourquoi pas, mais autant retirer l’attribut, non ?

## <q>Comme s’il était rendu</q>

Pour revenir sur la définition de la valeur `"false"` : <q>l’élément est exposé à l’API d’accessibilité comme s’il était rendu</q>. Que veut dire <q>comme s’il était rendu</q> ? Qu’est-ce qu’un élément non rendu ? Un élément en `display:none` ou encore en `visibility:hidden` ?

Donc si je fais :

```html
<span style="display:none" aria-hidden="false">Blu</span>
```

Mon <q>Blu</q> sera restitué sans être visible ?

Un peu comme si on utilisait une classe `.sr-only` ou `.visually-hidden` ? Mais pourquoi utilise-t-on ces classes, du coup ?
Oui, je lis dans vos pensées ! <span role="img" aria-label="visage très souriant aux yeux rieurs">&#x1F604;</span>

Eh bien j’ai testé et… ça ne fonctionne pas ! Ni dans Chrome, ni dans Firefox, avec VoiceOver. C’est sûrement pour ça que ces classes sont utiles, finalement.

Bon, du coup, je ne sais toujours pas quand utiliser `aria-hidden="false"`, et encore moins `aria-hidden="undefined"`.

## W3C

Eh bien, allons voir <a href="https://w3c.github.io/aria/#aria-hidden" hreflang="en">la spécification du W3C (<span lang="en">World Wide Web Consortium</span>)</a>.

Et là, tout y est !

On commence à avoir des éléments de réponse :

> <span lang="en">User agents determine an element’s hidden status based on whether it is rendered, and the rendering is usually controlled by CSS. For example, an element whose `display` property is set to `none` is not rendered.</span>

Traduction : <q>Les agents utilisateurs déterminent l’état masqué d’un élément selon qu’il est rendu ou non, et le rendu est généralement contrôlé par le CSS (<span lang="en">Cascading Style Sheets</span>). Par exemple, un élément dont la propriété `display` vaut `none` n’est pas rendu.</q>

Cela correspond à ce que l’on vient de dire, même si ça ne fonctionne pas.

> <span lang="en">An element will be excluded from the accessibility tree if it or any of its accessibility ancestors are hidden or have their `aria-hidden` attribute value set to `true`.</span>

Traduction : <q>Un élément sera exclu de l’arbre d’accessibilité si lui-même ou l’un de ses ancêtres dans cet arbre est masqué ou a son attribut `aria-hidden` défini à `true`.</q>

C’était la première piste, mais ça ne fonctionne pas non plus.

> <span lang="en">As of ARIA 1.3, `aria-hidden="false"` is now synonymous with `aria-hidden="undefined"`.</span>

Traduction : <q>Depuis ARIA (<span lang="en">Accessible Rich Internet Applications</span>) 1.3, `aria-hidden="false"` est désormais synonyme de `aria-hidden="undefined"`.</q>

Ah ! Il semblerait qu’il n’y ait plus de différence entre `aria-hidden="false"` et `aria-hidden="undefined"`.
Ça ne m’aide pas à savoir quand l’utiliser, mais on y retrouve une logique. Non ?

> <span lang="en">The original intent for `aria-hidden="false"` was to allow user agents to expose content that was otherwise hidden from the accessibility tree. However, due to ambiguity in the specification and inconsistent browser support for the `false` value, the original intent is no longer supported.</span>

Traduction : <q>L’intention initiale de `aria-hidden="false"` était de permettre aux agents utilisateurs d’exposer un contenu qui, sinon, serait masqué de l’arbre d’accessibilité. Cependant, en raison d’une ambiguïté dans la spécification et d’un support incohérent de la valeur `false` par les navigateurs, cette intention initiale n’est plus prise en charge.</q>

Bim ! Ce n’est plus supporté !

Donc, pour répondre à la question initiale, qui est de savoir quand utiliser `aria-hidden="false"`, la réponse est… jamais !

## Oups

Mais comment en suis-je arrivé à me poser ces questions déjà ? Ah oui, le message de Nico.

![Le message de Nico, transcrit plus haut.](./1.png)

Mais on va se rassurer en se disant qu’on était sur un cas isolé… Petite recherche dans tous nos dépôts :

![Recherche dans l’éditeur de code : « aria-hidden="false" », en excluant les fichiers .snap, donne neuf résultats dans neuf fichiers.](./2.png)

Bon, pas si isolé que ça…

Rassurez-vous : les neuf ont été corrigés depuis ! Il n’y a plus aucun attribut `aria-hidden="false"` dans nos dépôts.

## Conclusion

Première chose : il n’y a pas d’autre utilisation de l’attribut `aria-hidden` que `aria-hidden="true"`.

Les autres valeurs prévues par la spécification reviennent au même, c’est-à-dire à ne rien mettre du tout :

```html
<span>Blu</span>
<span aria-hidden>Blu</span>
<span aria-hidden="undefined">Blu</span>
<span aria-hidden="false">Blu</span>
```

- `aria-hidden` sans valeur, c’est une valeur vide, que <a href="https://w3c.github.io/aria/#document-handling_author-errors_states-properties" hreflang="en">la spécification traite comme <code>"undefined"</code></a> ;
- `"undefined"`, c’est justement la valeur par défaut ;
- et depuis ARIA 1.3, `"false"` est synonyme de `"undefined"`.

Mais attention, cela ne veut pas dire que n’importe quelle valeur fait l’affaire. Pour une valeur inconnue, <a href="https://w3c.github.io/aria/#document-handling_author-errors_states-properties" hreflang="en">la spécification</a> demande de la traiter comme `true`. Et là, les navigateurs ne sont pas d’accord :

```html
<span aria-hidden="no">Blu</span>
<span aria-hidden="0">Blu</span>
<span aria-hidden="null">Blu</span>
<span aria-hidden="false ">Blu</span>
<span aria-hidden="blu">Blu</span>
```

- dans Chrome, tous ces contenus sont masqués, comme le demande la spécification ;
- dans Firefox, ils sont tous lus.

Même Mac, même VoiceOver : c’est bien le navigateur qui fait la différence.

Oui, dans Chrome, `aria-hidden="no"` masque le contenu. Et même `"false "`, à cause d’une espace en trop. Mais pas dans Firefox. On retrouve bien le <q>support incohérent</q> dont parle la spécification. <span role="img" aria-label="visage souriant avec une goutte de sueur">&#x1F605;</span>

Du coup, première réflexion : est-ce que la documentation du MDN ne devrait pas aussi le préciser ? La force des standards, c’est qu’ils ne bougent pas trop, mais ils évoluent quand même, et c’est le cas ici. La spécification ne parle pas de dépréciation : `"false"` reste une valeur valide, elle n’a simplement plus d’effet particulier. Je pense que le MDN devrait au moins l’indiquer, voire déconseiller explicitement `"false"` et `"undefined"`, pour refléter ce que dit la spécification du W3C.

À un moment, j’ai pensé proposer de faire évoluer la spécification pour que `aria-hidden` devienne un attribut booléen, qui, par sa seule présence, empêcherait la restitution de son contenu. Dans l’idée des autres attributs booléens : `disabled`, `readonly`, `checked`, `selected`, `multiple`, `hidden`, etc.

Mais en faisant ça, on casserait l’existant. Les attributs booléens sont à `true` dès qu’ils sont présents, que l’on écrive `checked`, `checked=""`, `checked="checked"` (le classique, toi-même tu sais, l’ancien) ou même `checked="false"` (oui, oui).
Du coup, les personnes qui ont utilisé `aria-hidden="false"` (on ne sait pas trop pourquoi) se retrouveraient avec du contenu qui ne serait plus restitué, et ce n’était pas leur intention initiale (même si, entre nous, un site cassé pour avoir utilisé `aria-hidden="false"`, c’est un peu mérité).

Il faudrait peut-être proposer un autre attribut ? Mais `aria-hidden` est le candidat parfait, l’équivalent de l’attribut `hidden`.

Je pense que l’on va rester avec `aria-hidden="true"`.
