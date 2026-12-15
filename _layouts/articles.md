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


<main>
  <section>
    <div>[article]</div>
     <div class="title">     
{{ page.title }}
    </div>

  {{ content }}
  </section>
</main>

{% include footer.html %}
<script src="{{ '/assets/js/section-number.js' | relative_url }}"></script>
</body>
</html>
