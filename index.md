---
layout: home
title: About
permalink: /
---

# Selahattin Can Özcan

### Cancer Biology | Functional Genomics & Proteomics | Adaptive Mechanisms

<div class="bio-section">
  <div class="bio-text" markdown="1">

I'm a biologist trying to understand how cells make decisions in cancer. I started out as a veterinarian before turning to a PhD in biochemistry on cancer metabolism, then moved into centrosome biology and the mitotic disorders it drives in cancer cells, picking up high-throughput functional genomics and proximity proteomics along the way. That path took me through pancreatic cancer mouse models, single-cell methods, and the epigenetic regulation of stem cell differentiation and erythropoiesis. Most recently, I have been designing cell-type multiplexed CRISPR screens to dissect skin wound healing and cell-cell communication in cancer. I also build computational tools to make sense of it all, including [GLproxScape](https://github.com/scanozcan/GLproxScape) for genomic locus proteomics and [CAMUS](https://github.com/scanozcan/CAMUS) for cell-type multiplexed CRISPR screens.

The question running through all of this is how adaptive mechanisms are encoded, what determines the strategy a cell adopts when stress hits or nutrients run low, and why the same perturbation leads to different outcomes across tissues or genetic backgrounds. Evolutionary game theory is a useful lens here, framing a tumor as an ecosystem where cells compete, cooperate, and communicate, and variation in their behavior as strategy under constraint rather than noise. What I enjoy the most is the moment scattered screen hits and omics results start to form a coherent biological hypothesis.

  </div>
  <img src="{{ '/assets/images/profile.png' | relative_url }}" alt="Profile Photo" class="profile-photo">
</div>

{% assign news_posts = site.posts | where: "categories", "news" %}
{% if news_posts.size > 0 %}
## News

<div class="publications-grid">
  {% for post in news_posts limit:2 %}
  <div class="publication-item">
    <div class="publication">
      <div class="pub-title">
        <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
        {% if post.doi %}
          <a href="{{ post.doi }}" class="pub-icon-link" title="DOI">
            <i class="ai ai-doi"></i>
          </a>
        {% endif %}
        {% if post.github %}
          <a href="{{ post.github }}" class="pub-icon-link" title="GitHub" target="_blank" rel="noopener">
            <i class="fab fa-github"></i>
          </a>
        {% endif %}
      </div>
      <div class="pub-venue">{{ post.date | date: "%b %-d, %Y" }}</div>
    </div>
  </div>
  {% endfor %}
</div>
<p class="view-all"><a href="{{ '/blog/#news' | relative_url }}">View all &rarr;</a></p>
{% endif %}

{% assign blog_posts = site.posts | where: "categories", "general" %}
{% if blog_posts.size > 0 %}
## Recent Blog Posts

<div class="publications-grid">
  {% for post in blog_posts limit:4 %}
  <div class="publication-item">
    <div class="publication">
      <div class="pub-title">
        <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      </div>
      <div class="pub-venue">{{ post.date | date: "%b %-d, %Y" }}</div>
    </div>
  </div>
  {% endfor %}
</div>
<p class="view-all"><a href="{{ '/blog/#blog-posts' | relative_url }}">View all &rarr;</a></p>
{% endif %}
