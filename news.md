---
permalink: /news/
---

<!doctype html>
<html lang="en-GB">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Recent News | {{ site.title | escape }}</title>
    <link rel="canonical" href="{{ '/' | absolute_url }}">
    <meta http-equiv="refresh" content="0; url={{ '/#news' | relative_url }}">
  </head>
  <body>
    <p>Recent News is now on the <a href="{{ '/#news' | relative_url }}">About homepage</a>.</p>
    <script>
      window.location.replace({{ '/' | relative_url | jsonify }} + window.location.search + '#news');
    </script>
  </body>
</html>
