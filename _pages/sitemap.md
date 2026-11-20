---
permalink: /sitemap/
title: Sitemap
---

* [Home]({{ '/' | relative_url }})
* [Blog]({{ '/blog/' | relative_url }})
* [XML sitemap]({{ '/sitemap.xml' | relative_url }})
{% if site.posts.size > 0 %}
* [Posts by category]({{ '/categories/' | relative_url }})
* [Posts by tag]({{ '/tags/' | relative_url }})
{% endif %}
