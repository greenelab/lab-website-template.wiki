Components are how you add more complex content to your site beyond [[basic Markdown | Basic Formatting]].
They are building blocks for visual and interactive elements, sometimes called "widgets".

This template comes with many pre-made and flexible components so you can assemble your website however you want with ease.
Simply place the example code for one of the components below in one of your `index.md`'s or other markdown files, and it will appear in your site.

The basic syntax is:

```markdown
{% include some-component.html parameter="value" %}
```

## Table of Contents

- [📑 Section](#section)
- [🏁 Banner](#banner)
- [📷 Figure](#figure)
- [🖼️ Gallery](#gallery)
- [📰 Feature](#feature)
- [🔗 Link](#link)
- [🃏 Card](#card)
- [📇 Citation](#citation)
- [🏷️ Tags](#tags)
- [🎓 Role](#role)
- [👤 Portrait](#portrait)
- [📃 List](#list)
- [🔍 Search](#card-search)
- [▶️ Embeds](#embeds)

## Section

Each page's main content can be split up into sections.
The sections span the entire width of the page, and have alternating white and light-gray backgrounds by default.

Use this component to create a section break (i.e. end the previous section and start a new one), and/or to style sections.

```markdown

Previous section of content

{%
  include section.html
  break=false
  background="images/some-bg-image.jpg"
  dark=true
  full=true
%}

Next section of content
```

**`break`**

Whether to make a section break, or to just style the current section.
This parameter is only really needed when you want to style the first section on a page.

Defaults to `true`.

**`background`**

Background image to show under the current section (blended in with the solid background color to ensure there is enough contrast for text to be readable).
The image is [scaled to cover](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) the size of the section based on its contents.

Defaults to no image.

**`dark`**

Whether the current section should have a dark background color, instead of the default light background.
All of your text content in the section will switch from dark to light to stay readable.

Defaults to `false`

**`full`**

Whether to make the current section's content take up the full width of the page.
This is useful if you have a very detailed [figure](#figure) you want to show, or in combination with a [banner](#banner).

Defaults to `false`.

## Banner

A basic, full-width image.
If used in combination with a `full` [section component](#section), it spans the entire width of the page.

Similar to using a [section component](#section) with a `background`, except that the image isn't altered to maintain contrast for text readability (because no content can be put on top of this component).
Also, with the former, you may not see the full image.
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
  width="400px"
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

Explicitly set the width OR height of the image.
`width` accepts percent or pixels, like `75%` or `300px`.
`height` accepts pixels.

If neither are specified, defaults to the image's natural dimensions.
If both are specified, `width` takes priority to preserve the aspect ratio of the original image.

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

## Link

A link with icon and/or text.

The template has many common link types built-in.
To see the built-in types or to add your own, see [`/_data/links.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/links.yaml).

```markdown
{%
  include link.html
  type="twitter"
  link="some_twitter_handle"
  icon="fab fa-twitter-square"
  text="Follow us on Twitter"
  tooltip="Follow us on Twitter for cool tweets about nothing"
  style="button"
%}
```

**`type`**

The "type" of the link (see above).
Determines fallback icon/text/etc, and determines the full url to link to.

**`link`**

Where to link to, _without_ any prefixes like `@`, `www.`, etc.
This field gets inserted into a fully prefixed/formatted url based on the link `type` (see above).

If not specified, the link is not shown at all.

**`icon`**

The [Font Awesome Free](https://fontawesome.com/icons?m=free) icon class to use, or the filename of a custom (preferably SVG) icon in `/_includes`.

If not specified, no icon is shown.
If set to `""`, defaults to the fallback icon for the link type.

**`text`**

Text for the link, to the right of the icon.

If not specified, no text is shown.
If set to `""`, defaults to the fallback text for the link type.

**`tooltip`**

Text to show when hovering over the link.

If not specified, no tooltip is shown.
If set to `""`, defaults to the fallback tooltip for the link type.

**`style`**

The style variation of the link.

Set to `button` to make the link look like a button (rounded rectangle with a solid fill).

Defaults to a plain style.

## Card

A multi-size, flexible card with an image, link, text, and tags.

```markdown
{%
  include card.html
  image="images/space.jpg"
  link="https://nasa.gov/"
  name="Large Card"
  description="A cool description"
  tooltip="A cool tooltip"
  tags="tag A, tag B, tag C"
  repo="greenelab/lab-website-template"
  style="small"
%}
```

**`image`**

Url to an image for the card.

**`link`**

Url to link to when clicking the image or the title of the card.

**`name`**

Heading/title for the card.

**`description`**

Paragraph of text or Markdown to show under the card name.

**`tooltip`**

Text to show when hovering over the card.

**`tags`**

Tags to show at the bottom of the card.

See the [tags component](#tags).

**`repo`**

GitHub repo to automatically fetch additional tags (aka "topics") from.

**`style`**

The style variation of the card.

Set to `small` to make the card a bit smaller.

Defaults to a larger card.

## Citation

A citation for a particular source, with publication title, authors, publisher, date, thumbnail, tags, and extra links.

```markdown
{%
  include citation.html
  id="doi:10.7554/eLife.32822"
  style="rich"
%}
```

**`id`**

Identifier for the source you want to cite.
The component finds this id in `/_data/citations.yaml` and automatically displays the rest.

**`style`**

The style variation of the citation.

Set to `rich` to include [[thumbnail, tags, and extra links | Basic-Editing#automatic-citations]].

Defaults to a plain card with publication title, authors, publisher, and date.

## Tags

A list of tags as "chips" (colored pill shapes).

This component is used in other components such as the [card](#card) and [citation](#citation) components, and in other places in the template.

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

GitHub repo to automatically fetch additional tags (aka "topics") from.

## Role

A team member role, with icon, text, and description.

The template has a few common role types built-in.
To see the built-in types or to add your own, see [`/_data/links.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/roles.yaml).

```markdown
{%
  include role.html
  type="phd"
  description="Senior Researcher"
  text=true
%}
```

**`type`**

The "type" of the role (see above).
Determines the icon and text to show.

**`description`**

Team member's job title/position to show under the role text.

**`text`**

Whether to show text next to the icon, or in a tooltip when hovering over the icon.

Defaults to `false`.

## Portrait

A portrait for a team member, with image, link, name, and role.

```markdown
{%
  include portrait.html
  name="Tim Member"
  description="Junior Tim"
  image="images/team/tim.jpg"
  link="members/tim-member"
  role="programmer"
%}
```

**`name`**

Name of the team member to show under the image.

**`description`**

Team member's job title/position to show under the name.

**`image`**

Url to an image for the portrait.

**`link`**

Url to link to when clicking on the image or name.

**`role`**

Role type icon to show above the iamge.

See the [role component](#role).

## List

A generic and flexible way to automatically list large sets of items.

```markdown
{%
  include list.html
  data="tools"
  component="card"
  filters="group: featured"
  style="small"
%}
```

**`data`**

The name of the [[set of items | Basic Editing#Data and Collections]] to loop through.
Can be the name of a file in `/_data` (without the extension), or a collection (e.g. "posts" or "members").

**`component`**

The component to use for each item in the list, such as a [card](#card), [portrait](#portrait), etc.

Whichever component you use will expect each item in the list to have fields that match the component's parameters (except for the `style` parameter, see below).
For example, the [card component](#card) will look for `image`, `name`, `tags`, etc. on the item.

**`filters`**

Allows you to split your list into groups by any field, only displaying a "sub-list".
This is useful for splitting or sorting your list by certain traits, like displaying your students before your programmers.

Comma-separate filters to use multiple.
Leave a value blank to select all items that don't have that field specified.
Prefix a value with a `~` to look for partial matches instead of exact/full matches.

**`style`**

A `style` parameter to set on all of the components in the sub-list, so you don't have to set it manually on every item (see above).
This is the only field that works this way, because all other fields are likely to be different for each item, but you'll likely always want the `style` parameter to be the same for an entire sub-list.

#### Examples

This component is probably the most complex one, so here are some more examples:

```markdown
{% include list.html data="members" component="portrait" filters="role: programmer, status: alumni" %}
```

List all team members who have `role` equal to `programmer` AND `status` equal to `alumni`.

```markdown
{% include list.html data="members" component="portrait" filters="role: student" %}
{% include list.html data="members" component="portrait" filters="role: programmer" %}
{% include list.html data="members" component="portrait" filters="role: " style="small" %}
```

List students first, then programmers, then members with no specified `role` field at all, displaying a smaller portrait for the last group.

```markdown
{% include list.html data="events" component="card" filters="date: ~2020" %}
```

Show a list of events in `/_data/events.yaml` with the [card component](#card), only showing ones whose `date` fields contain "2020", effectively only showing the events from the year 2020.

## Search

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

All of your tools, software, datasets, etc. in [[resources.yaml | Basic Editing#resources]], in order, and filtered by `group`.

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

Uses the [[portrait component | Extra Components#portrait]].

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

### Latest YouTube Videos

<iframe width="600" height="400" src="https://www.youtube.com/embed/GMEHQQ7_4Yo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```