The tasks/files you'll most commonly be doing/using.

## Generic Folders

Any sub-folder you create in your repo will create a sub-folder in the resulting site.
For example, if you create a folder named `/awards` and put a [file named `index.md`](#index-files) in it, you'll have a page at `yoursite.com/awards`.

The pages built into this template – `/blog`, `/contact`, `/research`, `/resources`, `/team` – are just a side effect of this behavior.
If you want to change what pages are on your site, simply create/delete these folders, and update the [[header component | Components#header]].

## Index Files

"Index" is a web naming convention for referring to the "main" page of a particular folder.
The `index.md` file in the root of the repo is the landing/home page for your site.

Likewise, an `index.md` file in a sub-folder is the main page for that sub-folder.
Navigating to `yoursite.com/awards`, for example, would actually take you to `yoursite.com/awards/index.html`, generated from `/awards/index.md`.

```markdown
---
title: Awards
description: Description unique to this page
background: images/different-bg-for-this-page.jpg
---

Some text written in Markdown for the Awards page.
```

**`title`**

The title of the page to be shown in the tab name after the [site title](#config-file), like `Your Lab Website - Awards`.

**`description`**

Description of the page that will show under search engine results.
Overrides the site-wide default description in the [config file](#config-file).

**`background`**

Background image for the page, used in the header and footer.
Overrides the site-wide default background in the [config file](#config-file).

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

Unless noted otherwise, all links in `.yml` files, `.md` files, and components can be absolute links (e.g. `https://google.com/`) or relative links to items within your repo (e.g. `images/group-photo.jpg`).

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

## Logo

See the [[header component | Components#header]].

## Images

[`/images`](https://github.com/greenelab/lab-website-template/blob/main/images)

A default folder to hold all your site's images.
You can organize and place your images however you want though.
For example, you could put photos of your team in `/team/photos/` and just refer to them like `team/photos/anna-sun.jpg`.

To actually insert images into your site, see the [[figure component | Components#figure]] and the [[gallery component | Components#gallery]].

**Note**: `placeholder.svg` is a default fallback for any image that isn't specified or can't be loaded.

## Input Papers

[`/_data/research-input.yml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-input.yml)

Where you input your papers.
Provide an id for the paper (and some additional metadata if you want), and the template will automatically fill in the authors, publisher, date, etc. after completing the steps in the next section.

```yml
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

Identifier string that [Manubot](https://manubot.org/) can understand and cite: an identifier type (like `doi`, `url`, `isbn`,  `pmc`, `pmcid`, `pubmed`, `arxiv`, etc.), then a `:`, then the id of the paper.
[See here](https://github.com/manubot/manubot/blob/main/manubot/cite/handlers.py#L126) for a full list of identifier types that Manubot supports.

**`image`**

Url to a striking image for the paper.
Use a figure from the paper, or if there are none, a journal logo or issue cover.

**`repo`**

GitHub repo for the paper that the [[research list component | Components#research-list]] will automatically fetch tags (aka "topics") from and display.

**`tags`**

List of tags for the paper that the [[research list component | Components#research-list]] will display, along with any tags fetched from `repo`.
Can be a comma-separated string or an array.
Tags should generally be key topics/themes representing the paper.

**`extra-links`**

List of additional links for the paper, aside from the one Manubot returns for the citation, that the [[research list component | Components#research-list]] will display.

**`type` / `text` / `link`**

See the [[paper link component | Extra Components#paper-link]].

**`date` / `authors` / `publisher` / other**

In rare cases, you may want to override information that Manubot returns for the citation.
Any field you manually put in the input will be passed through untouched to the output.
If you do this, use the output file as a reference for what format the template expects certain fields to be in.
Most notably, dates should be `YYYY-MM-DD`.

## Generate Citations

Now that you've provided your paper id's per the previous section, we need to run a special Python script [`/_data/build-research.py`](https://github.com/greenelab/lab-website-template/blob/main/_data/build-research.py) to automatically fill in the authors, publisher, date, etc.
The script uses [Manubot](https://manubot.org/) to generate a citation for each paper, then exports the results.

#### On GitHub

Here's how to have GitHub run the script for you so you can conveniently preview and test changes to your papers on the GitHub website.

1. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your main website repo
2. If making changes from a fork† of your main website repo, [enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on the fork as well
3. Add or change the desired papers in `/_data/research-input.yml`
4. [Make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)† with the changes 
5. GitHub should automatically run the Python script
6. Citations should be automatically generated and exported to `/_data/research-output.yml`
7. GitHub should automatically commit the output file onto your pull request
8. The [[research list component | Components#research-list]] will now (in [pull request previews](#previewing-and-testing-changes-on-the-github-website) and when you merge the pull request) show the updated list of papers

† When possible, make pull requests from branches on your main website repo rather than from forks of it.
GitHub Actions still has certain [quirks](https://github.com/stefanzweifel/git-auto-commit-action/issues/117) and [limitations](https://github.com/stefanzweifel/git-auto-commit-action#using-the-action-in-forks-from-public-repositories) with forks, so theses processes will be more reliable with branches.

#### On your computer

Here's how to run the script manually so you can preview and test changes to your papers on your computer.

1. [Install Python](https://www.python.org/downloads/)
2. [Install pip](https://pip.pypa.io/en/stable/installing/)
3. [Install Manubot](https://github.com/manubot/manubot#installation)
4. Add or change the desired papers in `/_data/research-input.yml`
5. Run `./build.sh`, which will run the Python script
6. Citations should be automatically generated and output to `/_data/research-output.yml`
7. The [[research list component | Components#research-list]] will now show the updated list of papers

#### Citation Cache

If you have [hundreds of papers](https://greenelab.com/research/), generating the citations for all of them can take a while.
To save time, when going through the list of papers, the script skips ones that are already in the output (that have the same `id` field).
To clear this "cache", simply delete the output file.
Or if you want to re-generate the citation for a particular paper, find its entry in the output file and delete it.

**Note:** Even if a paper is skipped, [any field you manually put in the input](#input-papers) will still be copied over.

## Output Papers

[`/_data/research-output.yml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-output.yml)

Where your fully cited papers get exported after generating citations.
The [[research list component | Components#research-list]] will read from this file and display your papers wherever you put the component on your site.

## Resources

[`/_data/resources.yml`](https://github.com/greenelab/lab-website-template/blob/main/_data/resources.yml)

Where you input your tools, software, datasets, etc. to be displayed by the [[resource list component | Components#resource-list]].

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

## Team Members

[`/_members`](https://github.com/greenelab/lab-website-template/blob/main/_members)

Where your team member bios go.
Each file will automatically generate its own page according to its filename.
For example, a file with the name `tim-member.md` will generate a page at `yoursite.com/members/tim-member`.

The meta-data in each member file also determines what gets displayed in the [[team list component | Components#team-list]].

```markdown
---
title: Tim Member
image: images/team/some-image.jpg
role: programmer
group: current
search:
  - T Member
  - T. Member
  - Timothy Member
website: https://tims-website.com/
email: tim-member@email.com
twitter: tims_twitter

---

A bio for Tim, written in Markdown.
A descriptions of his academic studies, his recent accomplishments, his goals for the future, his likes/dislikes, etc.
Aim for one or two paragraphs.
```

**`title`**

Name to show on the team member's page.

**`image`**

Url to a profile image for the team member's page.

**`role`**

Role (e.g. "programmer", "undergrad", "phd", etc.) to assign to the team member.
See the [[role component | Extra Components#role]].

**`group`**

Arbitrary group (e.g. "new", "alumni", etc.) that the [[team list component | Components#team-list]] can filter by.

**`search`**

Team member pages have a link at the bottom that goes to the "research" page and [[searches | Components#card-search]] for any papers with the team member's name.
This field is a list of variations of the team member's name to search for that might be cited in papers.

**`website` / `email` / `twitter` / etc.**

Social media links/handles for the team member.
See the [[social link component | Extra Components#social-link]].

## Blog Posts

[`/_posts`](https://github.com/greenelab/lab-website-template/blob/main/_posts)

Where your blog posts go.
Each file will automatically generate its own page according to its filename.

Name your post files in the format `YYYY-MM-DD-your-post-title.md`.
For example, a file with the name `2020-04-26-intro-to-deep-learning` will generate a page at `yoursite.com/2020/04/26/intro-to-deep-learning`.

The meta-data in each post file also determines what gets displayed in the [[blog list component | Components#blog-list]].

```markdown
---
title: An ordinary day in the life of me
author: Tim Member
member-page: tim-member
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

**`member-page`**

Author's team member page filename (without `.md`).

**`tags`**

List of topics/themes for the blog post.
Can be a comma-separated string or an array.
Shows up on the post page and in the [[blog list component | Components#blog-list]].

## Favicons

[`/favicons`](https://github.com/greenelab/lab-website-template/blob/main/favicons)

A special folder for icons for when your site is bookmarked in a browser, added as an app shortcut on a phone, and shared on social media.
_These are important!_
Replace these images with variations of your own logo, taking care to match the size and cropping.
They can be transparent, but make sure they can be distinguished on any background, dark or light.

[realfavicongenerator.net](https://realfavicongenerator.net/) can help you generate all the necessary icon variations, but it goes overboard with its support for unused legacy browsers like Internet Explorer.
What's included in this template is a simplified subset that should work fine on all modern browsers.

**Note:** [`/_includes/favicons.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/favicons.html) and [`/favicons/site.webmanifest`](https://github.com/greenelab/lab-website-template/blob/main/favicons/site.webmanifest) assume this folder is called `/favicons`.

## Config File

[`_config.yml`](https://github.com/greenelab/lab-website-template/blob/main/_config.yml)

The main Jekyll configuration for your site.
Contains important site-wide settings and variables.

Changes to this file require re-running the [start script](#start-script).

Much of what is in this file is more appropriately documented on [https://jekyllrb.com/docs/configuration/](https://jekyllrb.com/docs/configuration/), but here are the more common fields you might want to edit.

```markdown
# site-wide variables
title: Your Lab Website
email: jane.smith@your-lab.com
google: Jane Smith # name to search on Google Scholar
github: your-lab
twitter: YourLabHandle # without the @
instagram: YourLabHandle # without the @
youtube: YourLabChannel

# base directory where site is hosted
baseurl: /your-lab-website

# default front matter parameters for markdown files
defaults:
  - scope:
      path: ""
    values:
      description: A description of your site.
      background: images/test-tube.jpg
      layout: default

# other stuff to ignore
...
```

**`title`**

Title of your site.
Appears in various spots in the template, but most notably, in the name of the tab and the [[header component | Components#header]].

**`email` / `google` / `github` / etc.**

Default social media links, notably used in the [[social link component | Extra Components#social-link]] and the [[footer component | Components#footer]].

**`baseurl`**

Tells Jekyll what directory your site is being hosted from, e.g. `some-domain.com/` vs `some-domain.com/some-folder`.
This affects how links between different pages on your site work and how testing the site on your computer works.

To start, you should set this to whatever you named your repo, because by default your site [[will be published | Get Started#publish-your-site]] at a url like `https://your-lab.github.io/your-lab-website/`.
If you're [[hooking up a custom domain | Get Started#hook-up-a-custom-domain]] or otherwise hosting your site from the root directory, set this to `""`.

**`defaults` → `description`**

Default description that will show under search engine results for any page.

**`defaults` → `background`**

Default background image for each page, used in the header and footer.

## Start Script

[`start.sh`](https://github.com/greenelab/lab-website-template/blob/main/_config.yml)

A convenient script to start and open the site on your computer.
From the folder where you cloned your website repo, run `./start.sh`.

## Build Script

[`build.sh`](https://github.com/greenelab/lab-website-template/blob/main/_config.yml)

A script to run if you are [generating automatic citations on your computer](#on-your-computer).
From the folder where you cloned your website repo, run `./build.sh`.