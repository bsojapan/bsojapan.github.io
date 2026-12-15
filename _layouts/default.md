---
---

<!DOCTYPE html>
<html lang="{{ page.lang | default: 'en' }}">
<head>
  <meta charset="UTF-8">
  <title>{{ page.title }} | Blue Sky and Oceans -- 1/144 or smaller scale vehicle models</title>

  {% include googlefont.html %}

  <link rel="stylesheet" href="{{ '/assets/css/styl_basee.css' | relative_url }}">

  {% include googletag.html %}
  
</head>

<body>

{% include header.html %}

<main>
  {{ content }}
</main>

{% include footer.html %}

</body>
</html>
