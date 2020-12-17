More advanced tasks/files that you might be doing/using if you want to customize the template.
Make sure you [[know what you're doing | Background Knowledge]]!

## 📁 Includes

[`/_includes`](https://github.com/greenelab/lab-website-template/tree/main/_includes)

Reusable, small snippets of HTML that can take parameters, aka [[components | Components]].
See the [[components | Components]] page for which ones you are meant to use or edit.

## 📁 Layouts

[`/_layouts`](https://github.com/greenelab/lab-website-template/tree/main/_layouts)

The HTML templates that all pages are built upon.

## 📁 Collection Folders

Any sub-folder prefixed with a `_` (other than the ones already mentioned) will become a [collection](https://jekyllrb.com/docs/collections/), which takes a group of files and generates a unique page for each.
You only need to make your own if you need a collection other than the ones already included in the template (`/_members`, `/_posts`).

## 💬 Blog post comments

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

## ⌨️ Liquid Whitespace

If you're customizing this template, you might run into whitespace quirks with Liquid and Markdown.

Liquid has [special syntax to trim whitespace](https://shopify.github.io/liquid/basics/whitespace/) on either side of Liquid tags.
Sometimes this matters, like when you have expressions on separate lines that might evaluate to blank, leading markdown to insert blank paragraphs, messing up layout.
We recommend only adding the trim syntax when you observe unwanted whitespace/paragraphs in your resulting site.
