More advanced tasks/files that you might be doing/using if you want to customize the template.
Make sure you [[know what you're doing | Background Knowledge]]!

## Table of Contents

- [💬 Blog Post Comments](https://github.com/greenelab/lab-website-template/wiki/Customization#blog-post-comments)
- [🎨 Theme](https://github.com/greenelab/lab-website-template/wiki/Customization#theme)
- [🎞️ Layouts](https://github.com/greenelab/lab-website-template/wiki/Customization#layouts)
- [🧱 Includes](https://github.com/greenelab/lab-website-template/wiki/Customization#includes)
- [🔌 Plugins](https://github.com/greenelab/lab-website-template/wiki/Customization#plugins)
- [📁 Collection Folders](https://github.com/greenelab/lab-website-template/wiki/Customization#collection-folders)
- [⬜ Whitespace Quirks](https://github.com/greenelab/lab-website-template/wiki/Customization#whitespace-quirks)
- [⚙️ Under the Hood](https://github.com/greenelab/lab-website-template/wiki/Customization#under-the-hodo)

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
Usually for these, you just create an account the paste the code snippet they give you anywhere you want a comment section to appear, e.g. at the bottom of [`/_layouts/post.html`](https://github.com/greenelab/lab-website-template/blob/main/_layouts/post.html).

Others just give you a plugin and the tools you need to run your own server, giving you greater privacy and security, but requiring more work to set up.

## Theme

[`/css`](https://github.com/greenelab/lab-website-template/tree/main/css)

[Style files](https://sass-lang.com/) that determine how the site and [[components | Components]] look.

[`/css/theme.scss`](https://github.com/greenelab/lab-website-template/blob/main/css/variables.scss) has a few overarching "theme" variables/settings you can change to make your site look a bit different from other sites made with the template.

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

Also, Markdown sometimes does not parse HTML correctly when tags of [inline HTML elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements) (like `<span>` or `<a>`) are on more than one line.

Avoid doing:

```html
<a
  href="https://some-site.com/"
  data-tooltip="Some Site"
>
  Some Site
</a>
```

and prefer this instead:

```html
<a href="https://some-site.com/" data-tooltip="Some Site">
  Some Site
</a>
```

## Under the Hood

Files and folders used internally by Jekyll or other tools in the setup.
You probably won't ever need to edit these.

- `404.md` - A fallback page for when a user goes to a page that doesn't exist on your site
- `.gitignore` - Files to not be tracked/included in your site's repo
- `/_site` - The "compiled" output of the entire Jekyll site.
  Changes to it will get overwritten every time the site is rebuilt.
  This folder is the actual content that GitHub Pages publishes as your live site.
- `/.github` - Files related to GitHub, including ones that execute automatic citations
- `Gemfile` and `Gemfile.lock` - Files that specify the package dependencies of the project.
  Similar to `package.json` and `package-lock.json` in [npm](https://docs.npmjs.com/cli/v7/configuring-npm/package-json).
