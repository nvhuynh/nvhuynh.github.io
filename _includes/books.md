<h3 class="subsection-title">Authored Books ({{ site.data.publications.books | size }})</h3>

<div class="book-list">
{% for book in site.data.publications.books %}
  <article class="book-item">
    <a class="book-cover-link" href="{{ book.url }}" target="_blank" rel="noopener">
      <img class="book-cover" src="{{ book.cover | remove_first: '/' }}" alt="{{ book.alt | escape }}" loading="lazy">
    </a>
    <div class="book-details">
      <p>{{ book.authors | replace: "N. V. Huynh", "<strong>N. V. Huynh</strong>" }}, <a href="{{ book.url }}" target="_blank" rel="noopener"><em>{{ book.title }}</em></a>, {{ book.publisher }}.</p>
      <a class="book-order" href="{{ book.order_url }}" target="_blank" rel="noopener">Order</a>
    </div>
  </article>
{% endfor %}
</div>
