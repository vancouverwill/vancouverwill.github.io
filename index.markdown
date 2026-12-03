---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default

images:
  - image_path: /assets/images/arbor2%20Large.jpeg
    thumb_image_path: /assets/images/arbor2%20Small.jpeg
    title: Arbor
  - image_path: /assets/images/deck_finished_combined%20Large.jpeg
    thumb_image_path: /assets/images/deck_finished_combined%20Small.jpeg
    title: Finished deck
  - image_path: /assets/images/pillar_3%20Large.jpeg
    thumb_image_path: /assets/images/pillar_3%20Small.jpeg
    title: Pillar
  - image_path: /assets/images/window_finished_1%20Large.jpeg
    thumb_image_path: /assets/images/window_finished_1%20Small.jpeg
    title: Finished window
---


<p>Heritage homes were built by people who took their time, and they deserve the same care today. We are a local carpenter focused on preserving the character of older houses, doing quality work that is built to last rather than replaced in a few years.</p>

<div class="demo">
<ul id="lightSlider">
  {% for image in page.images %}
    <li  data-thumb="{{ image.image_path }}">
      <img src="{{ image.image_path }}" />
    </li>
  {% endfor %}
</ul>
</div>

<p>Our approach is simple: repair before replacing. Wherever the original material can be saved, we save it &mdash; splicing in new wood where it has rotted, rebuilding profiles to match, and finishing the work properly so it holds up for decades. Repairing instead of tearing out keeps good timber out of the landfill and keeps the history of the house intact.</p>

<p>See our <a href="{{ '/services/restoration-projects/' | relative_url }}">restoration projects</a> for columns and windows, or our <a href="{{ '/services/large-projects/' | relative_url }}">larger projects</a> for arbors and decks.</p>
