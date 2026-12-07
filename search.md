---
layout: default
title: "Search"
---

# Search

<input id="q" class="searchbig" type="search" placeholder="Search for a boss, power, place…" autofocus>
<div id="res"></div>

<script>
(function () {
  var base = "{{ '/' | relative_url }}", data = [], q = document.getElementById("q"), res = document.getElementById("res");
  function norm(s) { return s.toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, ""); }
  function run() {
    var words = norm(q.value).split(/\s+/).filter(Boolean), html = "";
    if (!words.length) { res.innerHTML = ""; return; }
    data.forEach(function (d) {
      var hay = norm(d.t + " " + d.x), score = 0;
      for (var i = 0; i < words.length; i++) { if (hay.indexOf(words[i]) < 0) return; if (norm(d.t).indexOf(words[i]) >= 0) score += 10; score++; }
      var at = norm(d.x).indexOf(words[0]), snip = at < 0 ? d.x.slice(0, 160) : "…" + d.x.slice(Math.max(0, at - 60), at + 120) + "…";
      html += "<div class=\"hit\" data-s=\"" + score + "\"><a href=\"" + base + d.u + "\">" + d.t + "</a> <small>" + d.k + "</small><p>" + snip.replace(/</g, "&lt;") + "</p></div>";
    });
    res.innerHTML = html || "<p>Nothing found.</p>";
    var hits = Array.prototype.slice.call(res.querySelectorAll(".hit")).sort(function (a, b) { return b.dataset.s - a.dataset.s; });
    hits.forEach(function (h) { res.appendChild(h); });
  }
  fetch(base + "search.json").then(function (r) { return r.json(); }).then(function (j) {
    data = j; var m = location.search.match(/[?&]q=([^&]*)/); if (m) q.value = decodeURIComponent(m[1].replace(/\+/g, " ")); run();
  });
  q.addEventListener("input", run);
})();
</script>
