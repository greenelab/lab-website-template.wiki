Components are building blocks for visual and interactive elements on your site.

This template comes with many pre-made and flexible components so you can assemble your website however you want with ease.
Simply place the code for one of the components below in one of your `index.md`'s or other markdown files, and it will appear in your site.

Unless noted otherwise, all of the component parameters are optional and have graceful fallbacks.

[🧪 Component Demos 🧪]()

## Basic formatting

Most of this is just the formatting built into [Markdown](https://commonmark.org/help/).
Lookup help for Markdown for more thorough documentation.

#### Basic text styles

```markdown
_italic text_
```

```markdown
**bold text**
```

```markdown
~~strike-through text~~
```

#### List

```markdown
- list item 1
- list item 2
- list item 3
```

#### Link

```markdown
[Link text](https://some-website.org/)
```

#### Link to a page within your site

```markdown
[Meet our team!](team)
```

Unless noted otherwise, all links in `.yml` files, `.md` files, and components can be absolute links (e.g. `https://google.com/`) or relative links to items within your repo (e.g. `images/group-photo.jpg`).

#### Headings

```markdown
# Top level heading
## Secondary heading
### Very specific heading
#### Even more specific heading
```

#### Horizontal rule

```markdown
---
```

#### Table

With left-aligned, centered, and right-aligned columns.

```markdown
| TABLE | Game 1 | Game 2 | Game 3 | Total |
| :---- | :----: | :----: | :----: | ----: |
| Anna  |  144   |  123   |  218   |  485  |
| Bill  |   90   |  175   |  120   |  385  |
| Cara  |  102   |  214   |  233   |  549  |
```

#### Block quote

```markdown
> It was the best of times it was the worst of times.
> It was the age of wisdom, it was the age of foolishness.
> It was the spring of hope, it was the winter of despair.
```

#### Code block

With syntax highlighting.

````markdown
```javascript
// a comment
const popup = document.querySelector("#popup");
popup.style.width = "100%";
popup.innerText = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.";
```
````

#### In-line code

```markdown
This sentence has `inline code`, useful for making references to variables, packages, versions, etc. within a sentence.
```

#### Centered element

```markdown
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
{:.center}
```

#### Section break

```markdown
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

<!-- section break -->

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

Sections are the alternating white and light-gray backgrounds that span the entire width of the page.
We recommend putting a section break before every `# Heading 1` and `## Heading 2`.

#### Icons

This template includes [Font Awesome Free](https://fontawesome.com/), a large library of beautiful, clean, consistent, professionally-designed icons.
[Find the icon you want](https://fontawesome.com/icons?d=gallery&q=icon&m=free), and paste its HTML code right into your markdown:

```markdown
<i class="fas fa-flask"></i>
<i class="fas fa-microscope"></i>
<i class="fas fa-bacteria"></i>
<i class="fas fa-virus"></i>
```

Use the same [style](https://fontawesome.com/how-to-use/on-the-web/referencing-icons/basic-use) of icon across your site to maintain a consistent look.
See the [styling section](https://fontawesome.com/how-to-use/on-the-web/styling/sizing-icons) of their docs to see some of the easy ways you can modify the look of the icons.

## Centerer

An alternative method for centering arbitrary items that can't be centered with `{:.center}`, such as groups of other components:

```markdown
{% capture html %}
  {% include some-other-component.html %}
  {% include some-other-component.html %}
  {% include some-other-component.html %}
{% endcapture %}

{% include centerer.html html=html spaced=true %}
```

**`html`**

The string of HTML content to center, most conveniently obtained via [Liquid's capture function](https://shopify.github.io/liquid/tags/variable#capture).

**`spaced`**

Whether or not to add a bit of space between the items being centered.
Defaults to `false`.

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

Explicitly set the width and/or height of the image, in percent `%` or pixels `px`.
Most often you'll want either full width `100%` or fixed height e.g. `300px`, leaving the other dimension unspecified to preserve the aspect ratio of the original image.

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

You probably wont need to use these, as they're automatically used in the more common components.

## Card

A multi-size, flexible card with an image, a title link, markdown text, and extra rows for special items such as tags.

```markdown
{% capture other_component %}
{% include some-other-component.html %}
{% endcapture %}

{%
  include card.html
  size="large"
  image="images/space.jpg"
  link="https://nasa.gov/"
  title="Large card"
  truncate=2
  row1="A row of text"
  row2="Another row of text"
  row3=other_component
%}
```

**`size`**

Size and design of the card.
Can be `large`, `medium`, or `small`.

`large` and `medium` arrange the card vertically, image at the top, then title, then rows.
`small` arranges the card with the image on the left, and the title and rows on the right.

**`image`**

Url to an image for the card.

**`link`**

Url to link to when clicking the image or the title of the card.

**`title`**

Heading for the card.

**`truncate`**

How many first rows (not including the title) to truncate with an ellipsis `...` if too wide to fit in the card.

**`rowX`**

Row to put under the card image and title.
Can be text, markdown, or another component obtained via [Liquid's capture function](https://shopify.github.io/liquid/tags/variable#capture).

## Tags

A list of tags in "chips" (colored pill shapes).

```markdown
{%
  include tags.html
  tags="ovarian cancer, dataset, gene expression"
  repo="your-lab/some-repo"
%}
```

**`tags`**

List of tags to display, along with any tags fetched from `repo`.
Can be a comma-separated string or an array.

**`repo`**

GitHub repo to automatically fetch tags (aka "topics") from and display.

## Social Link

A social link
