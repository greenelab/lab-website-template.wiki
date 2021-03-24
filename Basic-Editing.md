The tasks/files you'll most commonly be doing/using.

## Table of contents

- [📁 Folders](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#folders)
- [📝 Index Files](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#index-files)
- [🗚 Basic Formatting](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#basic-formatting)
- [⚙️ Config File](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#config-file)
- [🖼️ Images](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#images)
- [📜 Research Papers](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#research-papers)
- [🧰 Resources](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#resources)
- [👥 Team Members](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#team-members)
- [🖊️ Blog Posts](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#blog-posts)
- [🎭 Favicons](https://github.com/greenelab/lab-website-template/wiki/Basic-Editing#favicons)

## Folders

Any sub-folder you create in your repo will create a sub-folder in the resulting site.
For example, if you create a folder named `/awards` and put a [file named `index.md`](#index-files) in it, you'll have a page at `yoursite.com/awards`.

The pages built into this template – `/blog`, `/contact`, `/research`, `/resources`, `/team` – are just a side effect of this behavior.
If you want to change what pages are on your site, simply create/delete these folders.

## Index files

"Index" is a naming convention for referring to the "main" page of a particular folder.
The `index.md` file in the root of the template is the landing/home page for your site.

Likewise, an `index.md` file in a sub-folder is the main page for that sub-folder.
Navigating to `yoursite.com/awards`, for example, would actually take you to `yoursite.com/awards/index.html`, generated from `/awards/index.md`.

_Example:_

```markdown
---
# front matter
title: Awards
description: Description for this page
header: images/header-for-this-page.jpg
footer: images/footer-for-this-page.jpg
---

Some text written in Markdown for the Awards page.
```

**`title`**

The title of the page.
Shown in the tab name along with your [site title](#config-file), e.g. `Your Lab Website - Awards`.

**`description`**

Description of the page that will show under search engine results.
Overrides the site-wide default description in the [config file](#config-file).

**`header`**

Background image for the header of the page.
Overrides the site-wide default header background in the [config file](#config-file).
Can be set to `none` to display a solid color.

**`footer`**

Background image for the footer of the page.
Overrides the site-wide default footer background in the [config file](#config-file).
Can be set to `none` to display a solid color.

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

#### Line breaks

```html
<br>
<br>
Text with extra blank lines above and below
<br>
<br>
```

#### Comments

```markdown
<!-- a comment in HTML -->

{% comment %}
A comment in Liquid
{% endcomment %}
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

Unless noted otherwise, all links in `.yaml` files, `.md` files, and components can be absolute links (e.g. `https://google.com/`) or relative links to items within your repo (e.g. `images/group-photo.jpg`).

#### Centered element

```markdown
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
{:.center}
```

The easiest way to center something.
Works for most elements.
Always try this first, then fall back to [[centerer component | Components#centerer]] if it doesn't work.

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

#### Icons

This template has [Font Awesome Free](https://fontawesome.com/) built-in, a large library of beautiful, clean, consistent, professionally-designed icons.
[Find the icon you want](https://fontawesome.com/icons?d=gallery&q=icon&m=free), and paste its HTML code right into your Markdown:

```markdown
<i class="fas fa-flask"></i>
<i class="fas fa-microscope"></i>
<i class="fas fa-bacteria"></i>
<i class="fas fa-virus"></i>
```

Use the same [style](https://fontawesome.com/how-to-use/on-the-web/referencing-icons/basic-use) of icon across your site to maintain a consistent look.
See the [styling section](https://fontawesome.com/how-to-use/on-the-web/styling/sizing-icons) of their docs to see some of the easy ways you can modify the look of the icons.
Several of the [[Components | Components]] use these icons.

## Config file

[`_config.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_config.yaml)

The main configuration for your site.
Contains important site-wide settings and variables.

_Example:_

```markdown
# site settings
title: Lab Website Template
description: An easy-to-use, flexible website template for labs, with automatic citations, GitHub tag imports, pre-built components, and more.
logo: images/logo.svg
header: images/header.jpg
footer: images/footer.jpg

# site nav bar
nav:
  - link: research
    tooltip: Published works
  - link: resources
    tooltip: Tools, datasets, and more
  - link: team
    tooltip: About our team
  - link: blog
    tooltip: Musings and miscellany
  - link: contact
    tooltip: Email, address, and location

# site social media
email: jane.smith@your-lab.com
google-scholar: Jane Smith
github: your-lab
twitter: YourLabHandle
instagram: YourLabHandle
youtube: YourLabChannel
rss: feed.xml

# base directory where site is hosted
baseurl: /lab-website-template

# other stuff to ignore
...
```

**`title`**

Title of your site.
Appears in various spots in the template, but most notably, in the name of the tab and the header.

If your title is longer/wider than "Lab Website Template", make sure to check [these lines in the header styles](https://github.com/greenelab/lab-website-template/blob/main/css/header.scss#L66).

**`description`**

Default description that will show under search engine results for any page.

**`logo`**

Logo image for the site, in `.svg`, `.png`, or `.jpg` format.
We strongly recommend you use `.svg`.
A square version of your logo without text and with tight cropping (small or no margins) will look the best.

If your logo already contains the title of your lab, `<!-- comment out -->` [this line in `/_includes/header.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/header.html#L12).

**`header`**

Default background image for the header on each page.

**`footer`**

Default background image for the footer on each page.

**`nav`**

Navigation links to show in the header of every page.

`link`: The page/folder to link to and the link text  
`tooltip`: Some text to show when hovering over the link

If your nav bar ends up being longer/wider than default one, make sure to check [these lines in the header styles](https://github.com/greenelab/lab-website-template/blob/main/css/header.scss#L66).

**`email` / `google-scholar` / `github` / etc.**

Social media links to show in the footer of every page, without `@` or other prefixes.
See the [[social link component | Extra Components#social-link]].

**`baseurl`**

Tells Jekyll what directory your site is being hosted from, e.g. `some-domain.com/` vs `some-domain.com/some-folder`.
This is necessary for links between different pages on your site to work.

To start, you should set this to whatever you named your repo, because by default your site [[will be published | Get Started#publish-your-site]] at a url like `https://your-lab.github.io/your-lab-website/`.
If you're [[hooking up a custom domain | Get Started#hook-up-a-custom-domain]] or otherwise hosting your site from the root directory, set this to `""`.

## Images

[`/images`](https://github.com/greenelab/lab-website-template/blob/main/images)

A default folder to hold all your site's images.
You can organize and place your images however you want though.
For example, you could put photos of your team in `/team/photos/` and just refer to them like `team/photos/anna-sun.jpg`.

To actually insert images into your site, use components like the [[figure component | Components#figure]] or the [[gallery component | Components#gallery]].

**Note**: `placeholder.svg` is a default fallback for any image that isn't specified or can't be loaded.

## Research papers

[`/_data/research.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research.yaml)

Where you input your papers for automatic citation.

Provide an id for the paper (and some additional metadata if you want), and the template will fill in the authors, publisher, date, etc. using [Manubot](https://manubot.org/).
Those details get saved to [`/_data/research-output.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-output.yml) which the [[research list component | Components#research-list]] displays.

_Example:_

```yaml
# a paper
- id: doi:10.12345
  image: https://image-database.com/some-image
  repo: your-lab/some-repo
  tags:
    - biology
    - big data
    - medicine
  extra-links:
    - type: source
      link: https://github.com/your-lab/some-repo
    - type: website
      text: My Personal Website
      link: http://some-website.com/

# another paper
...
```

**`id`**

Identifier that [Manubot](https://manubot.org/) can understand and cite:

An identifier type (like `doi`, `url`, `isbn`,  `pmc`, `pmcid`, `pubmed`, `arxiv`, etc.), then a `:`, then the id of the paper.

[See here](https://github.com/manubot/manubot/blob/main/manubot/cite/handlers.py) for a full list of identifier types that Manubot supports.

**`image`**

Url to a striking image for the paper.
Use a figure from the paper, or if there are none, a journal logo or issue cover.
[Here are some best practices for making a good thumbnail image](https://github.com/manubot/catalog#thumbnail-guidelines).

**`repo`**

GitHub repo for the paper that the [[research list component | Components#research-list]] will automatically fetch tags (aka "topics") from and display.

**`tags`**

List of tags for the paper that the [[research list component | Components#research-list]] will display, along with any tags fetched from `repo`.
Can be a comma-separated string or an array.
Tags should generally be key topics/themes representing the paper.

**`extra-links`**

List of additional links for the paper, aside from the one Manubot generates for the citation, that the [[research list component | Components#research-list]] will display.

**`type` / `text` / `link`**

See the [[paper link component | Extra Components#paper-link]].

**`date` / `authors` / `publisher` / other**

In rare cases, you may want to override information that Manubot generates for the citation.
Any field you manually put in the input will be passed through untouched to the output.
If you do this, use [`/_data/research-output.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-output.yml) as a reference for what format the template expects certain fields to be in.
Most notably, dates should be `YYYY-MM-DD`.

#### Citation cache

If you have [hundreds of papers](https://greenelab.com/research/), generating the citations for all of them can take a while.
To save time, when going through the list of papers, the template skips ones that are already in [`/_data/research-output.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-output.yml) (that have the same `id` field).
To clear this "cache", simply delete the output file.
Or if you want to re-generate the citation for a particular paper, find its entry in the output file and delete it.

**Note:** Even if a paper is skipped, any field you manually put in the input will still be copied over.

## Resources

[`/_data/resources.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/resources.yaml)

Where you input your tools, software, datasets, etc.
Displayed by the [[resource list component | Components#resource-list]].

_Example:_

```yaml
# a resource
- title: Some tool
  group: featured
  image: images/some-image.jpg
  link: https://some-link.org/
  description: A description of the tool.
  repo: your-lab/some-repo

# another resource
...
```

**`title`**

Heading to show for the resource.

**`group`**

Arbitrary group (e.g. "new", "featured", "legacy", etc.) that the [[resource list component | Components#resource-list]] can filter by.

**`image`**

Url to a striking image for the resource.

**`link`**

Url to link to for the resource.
The image and title become clickable links to this url.

**`description`**

Description of the resource.

**`repo`**

GitHub repo for the resource that the [[resource list component | Components#resource-list]] will automatically fetch tags (aka "topics") from and display.

## Team members

[`/_members`](https://github.com/greenelab/lab-website-template/blob/main/_members)

Where your team member bios go.
Displayed by the [[team list component | Components#team-list]].

Each file will automatically generate its own page according to its filename.
For example, a file with the name `tim-member.md` will generate a page at `yoursite.com/members/tim-member`.

_Example:_

```markdown
---
title: Tim Member
image: images/team/some-image.jpg
role: programmer
group: current
variations:
  - T Member
  - T. Member
  - Timothy Member
website: https://tims-website.com/
email: tim-member@email.com
twitter: tims_twitter

---

A bio for Tim, written in Markdown.
A descriptions of his academic studies, his recent accomplishments, his goals for the future, his likes/dislikes, etc.
One or two paragraphs is probably best.
```

**`title`**

Name to show on the team member's page.

**`image`**

Url to a portrait photo of the team member.

**`role`**

Role (e.g. "programmer", "undergrad", "phd", etc.) to assign to the team member.
See the [[role component | Extra Components#role]].

**`group`**

Arbitrary group (e.g. "new", "alumni", etc.) that the [[team list component | Components#team-list]] can filter by.

**`variations`**

Team member pages have a link at the bottom that goes to the "Research" page and [[searches | Components#card-search]] for any papers with the team member's name.
This field is a list of variations of the team member's name to search for that might be cited in papers.

**`website` / `email` / `twitter` / etc.**

Social media links/handles for the team member, without `@` or any other prefix.
See the [[social link component | Extra Components#social-link]].

## Blog posts

[`/_posts`](https://github.com/greenelab/lab-website-template/blob/main/_posts)

Where your blog posts go.
Displayed by the [[blog list component | Components#blog-list]].

Each file will automatically generate its own page according to its filename.
Name your post files in the format `YYYY-MM-DD-your-post-title.md`.
For example, a file with the name `2020-04-26-intro-to-deep-learning` will generate a page at `yoursite.com/2020/04/26/intro-to-deep-learning`.

_Example:_

```markdown
---
title: An ordinary day in the life of me
author: Tim Member
member: tim-member
tags:
  - biology
  - big data
  - medicine
---

A blog post written in Markdown.

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

**`title`**

Title for the blog post.

**`author`**

Author for the blog post.

**`member`**

Filename of the author's team member page (without `.md`).

**`tags`**

List of topics/themes for the blog post.
Can be a comma-separated string or an array.
Shows up on the post page and in the [[blog list component | Components#blog-list]].

## Favicons

[`/favicons`](https://github.com/greenelab/lab-website-template/blob/main/favicons)

A special folder for icons for when your site is bookmarked in a browser, added as an app shortcut on a phone, and shared on social media.
**These are important for your branding!**
Replace these images with variations of your own logo, taking care to match the size and cropping.
They can be transparent, but make sure they can be distinguished on any background, dark or light.

[realfavicongenerator.net](https://realfavicongenerator.net/) can help you generate all the necessary icon variations, but it goes overboard with its support for unused legacy browsers like Internet Explorer. 
What's included in this template is a simplified subset that should work fine on all modern browsers.

**Note:** [`/_includes/favicons.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/favicons.html) and [`/favicons/site.webmanifest`](https://github.com/greenelab/lab-website-template/blob/main/favicons/site.webmanifest) assume this folder is called `/favicons`.
