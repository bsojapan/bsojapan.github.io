---
---
<!DOCTYPE html>
<html lang="{{ page.lang | default: 'en' }}">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  
  <title>{{ page.title }} | Blue Sky and Oceans -- 1/144 or smaller scale vehicle models</title>
  {% include googlefont.html %}
  <link rel="stylesheet" href="{{ '/assets/css/style_contents.css' | relative_url }}">
  {% include googletag.html %}
</head>
<body>
  
{% include all-header.html %}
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
