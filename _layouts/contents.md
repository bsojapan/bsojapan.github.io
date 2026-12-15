---
---
<!DOCTYPE html>
<html lang="{{ page.lang | default: 'en' }}">
<head>
  {% include googlefont.html %}
  <link rel="stylesheet" href="{{ '/assets/css/style_contents.css' | relative_url }}">
  {% include googletag.html %}
  <meta name="description" content="{{ page.description | default: site.description | escape }}">
  {% include head.html %}
</head>
<body>
 {% include header.html %}
<main>
  <section>
    <div class="title">
{{ page.title }}{{ site.contents_subtitle_c }}
    </div>

  {{ content }}
  </section>
</main>

{% include footer.html %}
<script src="{{ '/assets/js/section-number.js' | relative_url }}"></script>
</body>
</html>
