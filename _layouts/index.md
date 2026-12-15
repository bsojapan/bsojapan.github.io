---
---
<!DOCTYPE html>
<html lang="{{ page.lang | default: 'en' }}">
<head>
    <!-- 🟢 Jekyll 4推奨：relative_url フィルターを使う -->
<link rel="stylesheet" href="{{ '/assets/css/style_contents.css' | relative_url }}">

  {% include googletag.html %} <!-- _includes/footer.html を読み込む -->
  {% include googlefont.html %} <!-- _includes/footer.html を読み込む -->
  

<title>
  {{ page.title }} | Blue Sky and Oceans -- 1/144 or smaller scale vehicle models 
</title>
</head>

<body>
  
{% include header.html %} <!-- _includes/header.html を読み込む -->

  <main>
  <section>
  <span class="title" >{{ page.title }}  {{ site.contents_subtitle_i }}</span>  
  </section>
 
{{ content }}
  </main>

  {% include footer.html %} <!-- _includes/footer.html を読み込む -->

</body>
</html>
