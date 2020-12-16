## Basic

#### 📁 Generic Folder

Any sub-folder you create in your repo will create a sub-folder in the resulting site.

For example, if you create a folder named `/awards` and put a file named [`index.md` file](#indexmd) in it, you'll have a page at `yoursite.com/awards`.
The pages built into this template (`/blog`, `/contact`, `/research`, `/resources`, `/team`) are just a side effect of this; they can be freely renamed.

#### 📝 Index Files

"Index" is a web naming convention for referring to the "main" page of a particular folder.
The `index.md` file in the root of the repo is the landing/home page for your site.

Likewise, an `index.md` file in a sub-folder is the main page for that sub-folder.
Navigating to `yoursite.com/awards`, for example, would actually take you to `yoursite.com/awards/index.html`, generated from `/awards/index.md`.

#### 📜 Input Papers

[`/_data/research-input.yml`](https://github.com/greenelab/lab-website-template/blob/main/_data/research-input.yml)

Where you input your papers for citation generation and for the [[research list component | Research List Component]].
Papers work a little bit different than the rest of the template.
Instead of typing out your citation manually, you just provide an identifier like a doi.

```yml
```

#### 📜 Generate Citations

To generate citations automatically, we need to run a special Python script [`/_data/build-research.py`](https://github.com/greenelab/lab-website-template/blob/main/_data/build-research.py) just for the citations.
The script uses [Manubot](https://manubot.org/) to generate a citation for each of your papers and exports the result.

##### On GitHub

Here's how to have GitHub run the script for you so you can conveniently preview and test changes to your papers on the GitHub website.

1. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your main website repo
2. If making changes from a fork† of your main website repo, [enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on the fork as well
3. Add or change the desired papers in `/_data/research-input.yml`
4. [Make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)† with the changes 
5. GitHub should automatically run the Python script
6. Citations will be automatically generated and output to `/_data/research-output.yml`
7. GitHub should automatically commit the output file onto your pull request
8. The _research list_ component will now (in [pull request previews](#previewing-and-testing-changes-on-the-github-website) and when you merge the pull request) show the updated list of papers

† When possible, make pull requests from branches on your main website repo rather than from forks of it.
GitHub Actions still has certain [quirks](https://github.com/stefanzweifel/git-auto-commit-action/issues/117) and [limitations](https://github.com/stefanzweifel/git-auto-commit-action#using-the-action-in-forks-from-public-repositories) with forks, so theses processes will be more reliable with branches.

##### On your computer

Here's how to run the script manually so you can preview and test changes to your papers on your computer.

1. [Install Python](https://www.python.org/downloads/)
2. [Install pip](https://pip.pypa.io/en/stable/installing/)
3. [Install Manubot](https://github.com/manubot/manubot#installation)
4. Add or change the desired papers in `/_data/research-input.yml`
5. Run `./build.sh`, which will run the Python script
6. Citations will be automatically generated and output to `/_data/research-output.yml`
7. The _research list_ component will now show the updated list of papers

#### 📜 Display Papers

Anywhere you want your list of papers to show up, put a [[research list component | Components#research-list]]

#### 🧰 Input Resources

[`/_data/resources.yml`](https://github.com/greenelab/lab-website-template/blob/main/_data/resources.yml)

Where you input your resources for the [[resource list component | Resource List Component]].

```yaml
```

#### 👥 Team Members

[`/_members`](https://github.com/greenelab/lab-website-template/blob/main/_members)

Where your team member bios go.
Each file will automatically generate its own page according to its filename.
A file with the name `alex-lee.md` will generate a page at `yoursite.com/memebers/alex-lee`.

```markdown
```

#### 🖊️ Blog Posts

[`/_posts`](https://github.com/greenelab/lab-website-template/blob/main/_posts)

Where your blog posts go.
Each file will automatically generate its own page according to its filename.

Name your post files in the format `YYYY-MM-DD-your-post-title.md`.
A file with the name `2020-04-26-intro-to-deep-learning` will generate a page at `yoursite.com/2020/04/26/intro-to-deep-learning`.

```markdown
```

#### 🎭 Icons

[`/icons`](https://github.com/greenelab/lab-website-template/blob/main/icons)

A special folder for icons for when your site is bookmarked in a browser, added as an app shortcut on a phone, and shared on social media.
_These are important!_
Replace these images with variations of your own logo, taking care to match the size and cropping.
They can be transparent, but make sure they can be distinguished on any background, dark or light.

[realfavicongenerator.net](https://realfavicongenerator.net/) can help you generate all the necessary icon variations, but it goes overboard with its support for unused legacy browsers like Internet Explorer.
What's included in this template is a simplified subset that should work fine on all modern browsers.

**Note:** [`/_includes/icons.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/icons.html) and [`/icons/site.webmanifest`](https://github.com/greenelab/lab-website-template/blob/main/icons/site.webmanifest) assume this folder is called `/icons`.


#### 🖼️ Images

[`/images`](https://github.com/greenelab/lab-website-template/blob/main/images)

A default folder to hold all your site's images.
You can organize and place your images however you want though.
For example, you could put photos of your team in `/team/photos/` and just refer to them like `team/photos/anna-sun.jpg`.

#### ⚙️ Config File

[`_config.yml`](https://github.com/greenelab/lab-website-template/blob/main/_config.yml)

The main Jekyll configuration for your site.
Contains important site-wide things like the site title, the site url, the default email/twitter/etc, the default background image, and more.

```markdown
```

#### 💻 Start Script

[`start.sh`](https://github.com/greenelab/lab-website-template/blob/main/_config.yml)

A convenient script to start and open the site on your computer.
From the folder where you cloned your website repo, run `./start.sh`.

#### 💻 Build Script

[`build.sh`](https://github.com/greenelab/lab-website-template/blob/main/_config.yml)

A convenient script to generate [[automatic citations | Automatic Citations]] on your computer.
From the folder where you cloned your website repo, run `./build.sh`.

## Customization

Make sure you know what you're doing if you touch these files!

**Note:** Liquid has [special syntax to trim whitespace](https://shopify.github.io/liquid/basics/whitespace/) on either side of Liquid tags.
Sometimes this matters, like when you have expressions on separate lines that might evaluate to blank, leading markdown to insert blank paragraphs, messing up layout.
We recommend only adding the trim syntax when you observe unwanted whitespace/paragraphs in your resulting site.

#### 📁 /_includes

Reusable, small snippets of HTML that can take parameters, aka [[components | Components]].
See the [[components | Components]] page for which ones you are meant to use or edit.

#### 📁 /_layouts

The HTML templates that all pages are built upon.



#### 📁 /_folder

Any other sub-folder prefixed with a `_` will become a [collection](https://jekyllrb.com/docs/collections/), which takes a group of files and generates a unique page for each.
You only need to make your own if you need a collection other than the ones already included in the template (`/_members`, `/_posts`).


#### Blog post comments

Having comments on blog posts (or elsewhere) isn't a trivial feature to implement.
There needs to be 1) a plugin on the page that lets users log in, read comments, and post new ones, and 2) a server running to receive, permanently store, and retrieve comments.

It's beyond the purview of this template to build in solution for this, but luckily there are many third party ones that can be easily integrated:

- [Disqus](https://disqus.com/)
- [Facebook Comments](https://developers.facebook.com/docs/plugins/comments/)
- [Hyvor Talk](https://talk.hyvor.com/)
- [Staticman](https://staticman.net/docs/)
- [Schnack](https://github.com/schn4ck/schnack)
- [Remark42](https://github.com/umputun/remark42)
- [Isso](https://github.com/posativ/isso)

...[to name a few](https://www.google.com/search?q=jekyll+comments).
Research the options [carefully](https://replyable.com/2017/03/disqus-is-your-data-worth-trading-for-convenience).

Some are full services that take care of the plugin and server for you.
Usually for these, you just create an account the paste the code snippet they give you anywhere you want a comment section to appear, eg at the bottom of `/_layouts/post.html`.

Others just give you a plugin and the tools you need to run your own server, giving you greater privacy and security, but requiring more work to set up.



## Under-the-hood

