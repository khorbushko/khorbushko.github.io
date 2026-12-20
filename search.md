---
layout: page
title: Search
permalink: /search/
---

<form id="fs-frm" name="search" accept-charset="utf-8" onsubmit="return false">

<!-- Html Elements for Search -->
<div id="search-container">
<input type="text" id="search-input" aria-label="Search posts" placeholder="type to search...">
<ul id="results-container"></ul>
</div>

<!-- Script pointing to search-script.js -->
<script src="../js/search-script.js" type="text/javascript"></script>

<!-- Configuration -->
<script>
SimpleJekyllSearch({
  searchInput: document.getElementById('search-input'),
  resultsContainer: document.getElementById('results-container'),
  json: '../search.json'
})
</script>
</form>
