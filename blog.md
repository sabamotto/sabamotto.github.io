---
layout: page
title: Blog
permalink: /blog/
description: 技術記事とエンジニアリングに関する考察
---

# ブログ

技術的な発見、学習ノート、プロジェクトの進捗などを共有していきます。

<div class="blog-posts">
  {% for post in site.posts %}
    <article class="blog-post-item">
      <h2 class="blog-post-title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h2>
      <div class="blog-post-meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y年%m月%d日" }}</time>
        {% if post.tags %}
          {% for tag in post.tags %}
            <span class="tag">#{{ tag }}</span>
          {% endfor %}
        {% endif %}
      </div>
      <div class="blog-post-excerpt">
        {{ post.excerpt | strip_html | truncate: 200 }}
      </div>
    </article>
  {% else %}
    <p>まだ記事がありません。近日公開予定です。</p>
  {% endfor %}
</div>