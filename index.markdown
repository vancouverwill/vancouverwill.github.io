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


<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc consequat lorem vel eros volutpat egestas. Nunc commodo ligula at libero ullamcorper scelerisque. Nulla a loborti.</p>

<div class="demo">
<ul id="lightSlider">
  {% for image in page.images %}
    <li  data-thumb="{{ image.image_path }}">
      <img src="{{ image.image_path }}" />
    </li>
  {% endfor %}
</ul>
</div>

<p>Phasellus venenatis tristique vestibulum. Proin non malesuada diam. Integer mi mauris, semper eget aliquet at, fermentum et purus. Donec efficitur vestibulum ex non consectetur. Sed dictum at purus nec luctus. Sed aliquam enim nec ex consequat, non congue nibh maximus. Suspendisse potenti. Morbi luctus nunc mauris, eu varius arcu viverra varius.</p>









