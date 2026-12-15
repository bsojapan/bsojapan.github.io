---
---

<!DOCTYPE html>
<html lang="{{ page.lang | default: 'en' }}">
<head>
{% include head.html %}
  {% include googlefont.html %}
  <!-- 🟢 Jekyll 4推奨：relative_url フィルターを使う -->
    <link rel="stylesheet" href="{{ '/assets/css/style_contents.css' | relative_url }}">
  {% include googletag.html %}
</head>
<body>
  
{% include header.html %}

  
</head>

<body>

{% include header.html %}

<main>
  {{ content }}
</main>

{% include footer.html %}

</body>
</html>
