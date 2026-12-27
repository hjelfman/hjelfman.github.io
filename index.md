---
layout: default
title: hjelfman
---

hi! my name is hazel! i currently live in new york city and work in the chemicals industry. in my free time i read, write, run, boulder, cook, and go to shows. some of my writing is below.

currently reading: working, the search for modern china 

currently cooking: brown butter rice crispies

currently bouldering: v4  

currently listening: jewish american prairie princess  

if you want to get coffee with me or otherwise meet me email me at hazel@hjelfman.com.

<div id="ui-container">
    <button onclick="displayRegexMatch()">load a leaf of grass</button>
</div>

<div id="output">
</div>

---

<div class="page-container">
  <main class="main-content">
    <h2 class="menu-section-heading">writing &amp; essays</h2>
    <ul class="menu-list">
      {% for post in site.posts %}
        {% assign raw = post.excerpt %}

        {%- comment -%} 1. Remove <figure>...</figure> blocks (including <figcaption> text) {%- endcomment -%}
        {% if raw contains "<figure" %}
          {% assign fig_parts = raw | split: "<figure" %}
          {% assign raw = fig_parts[0] %}
          {% for part in fig_parts offset: 1 %}
            {% if part contains "</figure>" %}
              {% assign fig_end = part | split: "</figure>" | first | append: "</figure>" %}
              {% assign rest = part | remove_first: fig_end %}
              {% assign raw = raw | append: " " | append: rest %}
            {% endif %}
          {% endfor %}
        {% endif %}

        {%- comment -%} 2. Strip HTML (including <img>) and prevent adjacent words from merging {%- endcomment -%}
        {% assign snippet = raw | replace: "<img", " <img" | strip_html | normalize_whitespace %}

        {%- comment -%} 3. Strip any unrendered Markdown image syntax: ![alt](url) {%- endcomment -%}
        {% if snippet contains "![" %}
          {% assign img_parts = snippet | split: "![" %}
          {% assign snippet = img_parts[0] %}
          {% for part in img_parts offset: 1 %}
            {% if part contains "](" and part contains ")" %}
              {% assign md_img = part | split: ")" | first | append: ")" %}
              {% assign rest = part | remove_first: md_img %}
              {% assign snippet = snippet | append: " " | append: rest %}
            {% else %}
              {% assign snippet = snippet | append: "![" | append: part %}
            {% endif %}
          {% endfor %}
          {% assign snippet = snippet | normalize_whitespace %}
        {% endif %}

        {%- comment -%} 4. If the excerpt was image-only, pull the first text paragraph from post.content {%- endcomment -%}
        {% if snippet == "" %}
          {% assign body = post.content %}
          {% if body contains "<figure" %}
            {% assign fig_parts = body | split: "<figure" %}
            {% assign body = fig_parts[0] %}
            {% for part in fig_parts offset: 1 %}
              {% if part contains "</figure>" %}
                {% assign fig_end = part | split: "</figure>" | first | append: "</figure>" %}
                {% assign rest = part | remove_first: fig_end %}
                {% assign body = body | append: " " | append: rest %}
              {% endif %}
            {% endfor %}
          {% endif %}

          {% if body contains "<p>" %}
            {% assign paragraphs = body | split: "<p>" %}
            {% for p in paragraphs offset: 1 %}
              {% assign text = p | split: "</p>" | first | replace: "<img", " <img" | strip_html | normalize_whitespace %}
              {% if text contains "![" %}
                {% assign img_parts = text | split: "![" %}
                {% assign text = img_parts[0] %}
                {% for part in img_parts offset: 1 %}
                  {% if part contains "](" and part contains ")" %}
                    {% assign md_img = part | split: ")" | first | append: ")" %}
                    {% assign rest = part | remove_first: md_img %}
                    {% assign text = text | append: " " | append: rest %}
                  {% else %}
                    {% assign text = text | append: "![" | append: part %}
                  {% endif %}
                {% endfor %}
                {% assign text = text | normalize_whitespace %}
              {% endif %}
              {% if text != "" %}
                {% assign snippet = text %}
                {% break %}
              {% endif %}
            {% endfor %}
          {% endif %}
        {% endif %}

        <li class="menu-item">
          <div class="menu-row">
            <a class="menu-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
            <span class="menu-leader" aria-hidden="true"></span>
            <time class="menu-date" datetime="{{ post.date | date_to_xmlschema }}">
              {{ post.date | date: "%b %Y" }}
            </time>
          </div>
          {% if snippet != "" %}
            <p class="menu-snippet">{{ snippet | truncatewords: 22 }}</p>
          {% endif %}
        </li>
      {% endfor %}
    </ul>

  </main>

  <aside class="sidebar">
    <section>
      <h3>cool links</h3>
      <ul>
        <li><a href="https://www.amaranthineshards.com" target="_blank" rel="noopener">amaranthine shards</a> &mdash; hemlock</li>
        <li><a href="https://vivianrogers.me/" target="_blank" rel="noopener">vivian</a></li>
        <li><a href="https://chellipse.xyz/" target="_blank" rel="noopener">chell</a></li>
        <li><a href="https://synestheizure.net" target="_blank" rel="noopener">jess</a></li>
      </ul>
    </section>
  </aside>
</div>
<script>
async function displayRegexMatch() {
    const displayArea = document.getElementById('output');
    displayArea.innerHTML = '<p>finding a leaf...</p>';

    try {
        const response = await fetch('https://hjelfman.com/grass.txt');
        if (!response.ok) throw new Error('grass.txt not found.');

        let text = await response.text();

        // 1. Fix Windows line endings (\r\n -> \n)
        text = text.replace(/\r\n/g, '\n');

        // strip Project Gutenberg header/footer boilerplate
        const startIdx = text.indexOf('*** START OF');
        if (startIdx !== -1) text = text.slice(text.indexOf('\n', startIdx) + 1);
        const endIdx = text.indexOf('*** END OF');
        if (endIdx !== -1) text = text.slice(0, endIdx);

        // 2. Split by two or more newlines now that \r is removed
        const blocks = text.split(/\n{2,}/).map(b => b.trim());
        let currentTitle = 'Leaves of Grass'; // Fallback title
        const leaves = [];

        for (const block of blocks) {
            if (!block) continue;

            const lines = block.split('\n').map(l => l.trim());
            
            // A block with 1 line is likely a title or a section divider
            if (lines.length === 1) {
                const line = lines[0];
                // Skip generic Gutenberg headers or long line dividers, otherwise treat as title
                if (!line.startsWith('BOOK') && line.length < 60) {
                    currentTitle = line;
                }
                continue;
            }

            // A block with multiple lines is a stanza
            // Clean up individual line padding within the stanza
            const stanza = lines.join('\n');
            if (stanza.length > 5) {
                leaves.push({ title: currentTitle, text: stanza });
            }
        }

        if (leaves.length === 0) {
            displayArea.innerHTML = '<p>walt whitman not found</p>';
            return;
        }

        // Select a random stanza
        const leaf = leaves[Math.floor(Math.random() * leaves.length)];
        
        // Escape HTML to prevent XSS injection
        const escape = s => s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
        const formattedLines = escape(leaf.text).split('\n').join('<br>');

        displayArea.innerHTML = `
            <p class="leaf-title" style="font-weight: bold; margin-bottom: 0.5em;">${escape(leaf.title)}</p>
            <p class="leaf-body poem-reveal" style="line-height: 1.5;">${formattedLines}</p>
        `;
    } catch (err) {
        displayArea.innerHTML = `<p style="color:red">ERROR: ${err.message}</p>`;
    }
}
</script>
