Components are building blocks for visual and interactive elements on your site.
This template comes with many pre-made and flexible components so you can assemble your website however you want with ease.
Simply place the example code for one of the components below in one of your `index.md`'s or other markdown files, and it will appear in your site.

The basic syntax is:

```markdown
{% include some-component.html parameter="value" %}
```

[🧪 Component Demos 🧪](https://greenelab.github.io/lab-website-template/)

## Table of Contents

- [📑 Section](#section)
- [🏁 Banner](#banner)
- [🖼️ Figure](#figure)
- [📷 Gallery](#gallery)
- [📰 Feature](#feature)
- [🔗 Big Link](#big-link)
- [💠 Centerer](#centerer)
- [🔍 Card Search](#card-search)
- [🔬 Research List](#research-list)
- [🧰 Resource List](#resource-list)
- [👥 Team List](#team-list)
- [🖊️ Blog List](#blog-list)
- [▶️ Embeds](#embeds)

## Section

Each page's main content should be split up into sections.
The sections span the entire width of the page, and have alternating white and light-gray backgrounds by default.

Sections are written a bit differently than the other components.

#### Break

Putting `<!-- section break -->` in your markdown ends the previous section and starts a new one.

```html
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

<!-- section break -->

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
```

We recommend putting a section break before every `# Heading 1` and `## Heading 2` to visually break up your content and make it more readable.

#### Dark

Putting `<!-- section dark -->` in your markdown makes the current section have a dark background color, instead of the default light background.
All of your text content in the section will switch from dark to light to stay readable.

```html
Previous section of content with default light background

<!-- section break -->

<!-- section dark -->

New section of content that stands out with dark background
```

#### Background

Putting `<!-- section background images/some-bg-image.jpg -->` in your markdown will put a background image under the current section (blended in with the solid background color to ensure there is enough contrast for text to be readable).

The image is [scaled to cover](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) the size of the section based on its contents.

```html
Plain boring section...

<!-- section break -->

<!-- section background images/explosion.jpg -->

Exciting section with explosion image as its background!
```

#### Full

Putting `<!-- section full -->` in your markdown makes the current section's content take up the full width of the page.
This is useful if you have a very detailed [figure](#figure) you want to show, or in combination with the [banner component](#banner).

```html
Some previous section content

<!-- section break -->

<!-- section full -->

{% include banner.html image="images/banner.jpg" %}
```

## Banner

A basic, full-width image.
If used in combination with `<!-- section full -->`, it spans the entire width of the page.

Similar to using `<!-- section background -->`, except that the image isn't altered to maintain contrast for text readability, because no content is put on top of this component.
Also, with `<!-- section background -->`, you may not see the full image.
With this, you will always see the full image, in the original aspect ratio.

```markdown
{% include banner.html image="images/banner.jpg" %}
```

**`image`**

Url to an image for the banner.

## Figure

An image, a caption, and a link.

```markdown
{%
  include figure.html
  image="images/group-photo.jpg"
  caption="The team at our annual Christmas party, 2025"
  link="team"
  width="100%"
  height="300px"
  flat="true"
%}
```

**`image`**

Url to an image for the figure.

**`caption`**

Caption for the figure.
Can contain Markdown.

**`link`**

Url to link to when clicking on the image.

**`width` / `height`**

Explicitly set the width and/or height of the image, in percent or pixels like `75%` or `300px`.
Defaults to `100%` width if neither are specified.
Most often you'll want to set only the width or only the height, to leave the other dimension unset/automatic and preserve the aspect ratio of the original image.

**`flat`**

Whether or not to remove the visual effects from the image, such as the shadow and zoom on hover.
Useful for transparent images that you want to blend in with the background.
Defaults to `false`.

## Gallery

A gallery of images, with links and tooltips.

```markdown
{%
  include gallery.html
  image1="images/cell.jpg"
  link1="https://cell.com/"
  tooltip1="Cell"
  image2="images/virus.jpg"
  link2="https://virus.com/"
  tooltip2="Virus"
  image3="images/cell.jpg"
  image4="images/virus.jpg"
  image5="images/bacteria.jpg"
%}
```

**`imageX`**

Url to the image.

**`linkX`**

Url to link to when clicking the image.

**`tooltipX`**

Tooltip to show when hovering over the image.

## Feature

An image, a heading, some text, and a link.
Useful for your home page, where you want to highlight key points about your lab.
If you put multiple of these components in a row, the image and text sides alternate.

```markdown
{%
  include feature.html
  image="images/group-photo.jpg"
  link="team"
  title="Meet our team"
  text="Our team is made up of people all around the globe, dedicated to transparent and reproducible science."
%}
```

**`image`**

Url to an image for the feature.

**`link`**

Url to link to when clicking on the image.

**`title`**

Heading for the feature.
A few words work best.

**`text`**

Text to show below the heading.
Can contain Markdown.

## Big Link

A big link with icon and text.
Useful for emphasizing important links, such as other key pages on your site that aren’t in the top nav bar.

```markdown
{% capture html %}
  {% include big-link.html icon="fas fa-hands-helping" text="Join the team" link="join" %}
  {% include big-link.html icon="fas fa-user-friends" text="Collaborators" link="collaborators" %}
{% endcapture %}

{% include centerer.html html=html spaced=true %}
```

**`icon`**

The [Font Awesome Free](https://fontawesome.com/icons?m=free) icon class to use in the link.

**`text`**

Text for the link, to the right of the icon.

**`link`**

Url to link to.

**`button`**

Whether or not to make the link look like a button (make it a rounded rectangle with a solid fill).
Defaults to `false`.

## Centerer

An alternative method for centering arbitrary items that can't be centered with [[{:.center} | Basic Formatting#centered-element]], such as groups of other components.

```markdown
{% capture contents %}
  {% include some-other-component.html %}
  {% include some-other-component.html %}
  {% include some-other-component.html %}
{% endcapture %}

{% include centerer.html contents=contents spaced=true %}
```

**`contents`**

Content (Markdown, HTML, etc.) to center.
The easiest way to get this content is with [Liquid's capture function](https://shopify.github.io/liquid/tags/variable#capture).

**`spaced`**

Whether or not to add a bit of space between the items being centered.
Defaults to `false`.

## Card Search

A search box to find all [[card components | Extra Components#card]] (like the ones used in the list components below) on the page that contain certain words/names.

The user can type in "terms" (single words) or "phrases" (quoted multiple words), like `term1 term2 "full phrase 1" "full phrase 2"`.
Cards that contain **all of the terms** and **at least one of the phrases** will be considered a match.
Search words will be highlighted in the results (if they're longer than 2 characters).
Searching is case insensitive.

On any page where you have this component, you can append `?search=some search terms` to the url to prepopulate the search box and run the search.
This functionality is used on [[team member | Basic Editing#team-members]] pages.
Each member has a link below their bio that goes to the "Research" page and automatically searches for papers they contributed to.

```markdown
{% include card-search.html subject="papers" %}
```

**`subject`**

What the search is being used for, e.g. "papers".
Appears in the `Showing X of N papers` text underneath the component.

## Research List

All of your papers in [[research.yaml | Basic Editing#research]] with automatically generated citations, sorted from newest to oldest, and grouped into `### Heading 3`'s by year.

Reads from the file [`/_data/research-output.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-output.yml), automatically generated from [`/_data/research.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research.yml).

Uses the [[card component | Extra Components#card]] (small).

```markdown
{% include research-list.html %}
```

## Resource List

All of your tools, software, datasets, etc. in [[resources.yaml | Basic Editing#resources]], in order, and filtered by `type`.

Uses the [[card component | Extra Components#card]].

```markdown
{% include resource-list.html group="featured" size="large" %}
```

**`group`**

List only the resources that have been assigned this `group` in [[resources.yaml | Basic Editing#resources]].
This way, you can use this component multiple times in a row to put your resources in order of `group`, and even make different groups different sizes.

Set to `""` to list the resources that have no assigned `group`.
Delete field entirely to list all resources.

**`size`**

What size of [[card component | Extra Components#card]] to use.

## Team List

All of your team members in [[/_members | Basic Editing#team-members]], in order, and filtered by `role` or `group`.

Uses the [[portrait component | Extra Components#portrait]]

```markdown
{% capture html %}
  {% include team-list.html role="pi" group="" %}
  {% include team-list.html role="phd" group="" %}
  {% include team-list.html role="programmer" group="" %}
  {% include team-list.html role="pi" group="alumni" mini=true %}
  {% include team-list.html role="phd" group="alumni" mini=true %}
  {% include team-list.html role="programmer" group="alumni" mini=true %}
{% endcapture %}

{% include centerer.html html=html %}
```

**`role`**

List only the team members that have been assigned this `role` in [[/_members | Basic Editing#team-members]].

Set to `""` to list the members that have no assigned `role`.
Delete field entirely to list all roles.

**`group`**

List only the team members that have been assigned this `group` in [[/_members | Basic Editing#team-members]].

Set to `""` to list the members that have no assigned `group`.
Delete field entirely to list all groups.

**`mini`**

Whether or not to make the portrait mini.
Useful for larger lists of people, such as past team members.
Defaults to `false`.

<!--
**`order`**

Comma-separated list of [[team member page | Basic Editing#team-members]] filenames (without extensions) in a specific order, e.g. `i-am-important, tim-member, lois-onthe-totempole`.
Only necessary if sorting by `role` (as in the example above) isn't sufficient.
-->

## Blog List

All of your blog posts in  [[/_posts | Basic Editing#blog-posts]], sorted from newest to oldest, and grouped into [sections](#section) by year.

```markdown
{% include blog-list.html %}
```

## Embeds

Most social media sites have some sort of way to embed content posted there into other websites.
[Here is Twitter's](https://publish.twitter.com/) for embedding timelines and the like.
For YouTube, go to a video, click share, then embed.

To put these embeds in your site, all you have to do is paste the code they give you straight into your markdown, like this:

```markdown
### Latest Tweets

<a class="twitter-timeline" data-width="400" data-height="400" href="https://twitter.com/GreeneScientist?ref_src=twsrc%5Etfw">Tweets by GreeneScientist</a> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
{:.center}

### Latest YouTube Videos

{% capture contents %}
<iframe width="600" height="400" src="https://www.youtube.com/embed/GMEHQQ7_4Yo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
{% endcapture %}

{% include centerer.html contents=contents %}
```
