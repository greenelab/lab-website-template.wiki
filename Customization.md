More advanced tasks/files that you might be doing/using if you want to customize the template.
Make sure you [[know what you're doing | Background Knowledge]]!

## Blog Post Comments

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
Usually for these, you just create an account the paste the code snippet they give you anywhere you want a comment section to appear, e.g. at the bottom of `/_layouts/post.html`.

Others just give you a plugin and the tools you need to run your own server, giving you greater privacy and security, but requiring more work to set up.

## Theme

[`/css`](https://github.com/greenelab/lab-website-template/tree/main/css)

Sass style files that determine how the site and [[components | Components]] look.

[`/css/theme.scss`](https://github.com/greenelab/lab-website-template/blob/main/css/variables.scss) has a small convenient list of site-wide "theme" variables.
Particularly, you should **change your site's accent color and fonts** to differentiate it from other sites built with the template.

If you need to add your own custom styles, make a new `.scss` file here and add it to the list in [`/_includes/styles.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/styles.html).

## Layouts

[`/_layouts`](https://github.com/greenelab/lab-website-template/tree/main/_layouts)

The HTML templates that all pages are built upon.

`default.html` is the default layout for all pages, and should never really be edited.

Team member pages and blog post pages have their own layouts in `member.html` and `post.html`, which inherit from `default.html`, and can be edited to add/remove/rearrange sections.

## Includes

[`/_includes`](https://github.com/greenelab/lab-website-template/tree/main/_includes)

Reusable, small snippets of HTML that can take parameters.
This is where the code for [[components | Components]] are, if you need to edit them.
See the [[components | Components]] page for which ones you are meant to use or edit.

Basic syntax:

```
{% include file-name.html parameter="value" %}
```

_Special Note:_

You can also put SVGs you wish to inline in this folder.
Inlining an SVG means putting its source code directly into the page, instead of linking to it as a separate file using an [`<img>` tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img).
This allows you to style an SVG (things like fill color, stroke width, etc) from outside of it.
This way you can use the same image in multiple different contexts without duplicating it.
For example, you can have a single logo file, and color it white when on a dark background, and color it black when on a light background.
Try using [`currentColor`](https://www.digitalocean.com/community/tutorials/css-currentcolor) in your SVG to have it always match the color of text it appears next to.
Or if you're more advanced, you can style your SVG with separate CSS where needed.

## Plugins

[`/js`](https://github.com/greenelab/lab-website-template/tree/main/js)

JavaScript files that add interactive features to the site, such as tooltips.
These plugins have some configuration options, but edit with care.

## Collection Folders

Any sub-folder prefixed with a `_` will become a [collection](https://jekyllrb.com/docs/collections/).
You only need to make your own if you need a collection of items other than the ones already included in the template (`/_members` and `/_posts`).

## Whitespace Quirks

If you're customizing this template, you might run into whitespace quirks with Liquid and Markdown.

Liquid has [special syntax to trim whitespace](https://shopify.github.io/liquid/basics/whitespace/) on either side of Liquid tags.
Sometimes this matters, like when you have expressions on separate lines that might evaluate to blank, leading markdown to insert blank paragraphs, messing up layout.
We recommend only adding the trim syntax when you observe unwanted whitespace/paragraphs in your resulting site.

## Under the Hood

Files and folders used internally by Jekyll or other tools in the setup.
You probably won't ever need to edit these.

- `404.md` - A fallback page for when a user goes to a page that doesn't exist on your site.
- `.gitignore` - Files to not be tracked/included in your site's repo.
- `/.github` - Files related to GitHub Actions that help [[build the research page | Basic Editing#generate-citations]].
- `/_site` - The "compiled" output of the entire Jekyll site.
  Changes to it will get overwritten every time the site is rebuilt.
  This folder is also what GitHub reads to make the GitHub Pages site.
- `/.jekyll-cache` - Cache so that Jekyll can build and re-build the site quickly.
- `debug.log` - Jekyll outputs this log when something goes wrong compiling the site.
- `Gemfile` and `Gemfile.lock` - Files that specify the package dependencies of the project.
  Similar to `package.json` and `package-lock.json` in `npm`.
