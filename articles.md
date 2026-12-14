---
title: "Articles"
order: 1
in_menu: true
blog_index: true
---
<aside>
  S'abonner via le <a href="{{ '/feed.xml' | relative_url }}">flux RSS</a>
  (<a href="https://flus.fr/carnet/a-quoi-servent-les-flux.html">c'est quoi ?</a>)
</aside>


{% for post in site.posts %}
<hr>
<article class="Sophie Adenot">
  <h2>
    <a href="{https://www.lemonde.fr/sciences/article/2022/11/23/l-astronaute-francaise-sophie-adenot-integre-la-nouvelle-promotion-de-l-agence-spatiale-europeenne_6151278_1650684.html}"> {l-astronaute-francaise-sophie-adenot-integre-la-nouvelle-promotion-de-l-agence-spatiale-europeenne} </a>
  </h2>

  <a href="{{post.url | relative_url}}"> Lire l'article ➞ </a>
</article>
<article class="blog-item">
  <h2>
    {{ post.le nouvel internet}
https://www.librealire.org/l-europe-numerique-c-est-maintenant-louis-pouzin-fic-2017}
  </h2>

  <a href="{{post.url | relative_url}}"> Lire l'article <span aria-hidden="true">➞</span></a>
</article>
<hr />
{% endfor %} 