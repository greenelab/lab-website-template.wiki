A full and detailed listing of what each file and folder in the template is for.

## Yours

Files and folders you're likely to use.

#### 📁 /folder

Any sub-folder you create in your repo will create a sub-folder in the resulting site.

For example, if you create a folder named `/awards` and put a file named [`index.md` file](#indexmd) in it, you'll have a page at `yoursite.com/awards`.
The pages built into this template (`/blog`, `/contact`, `/research`, `/resources`, `/team`) are just a side effect of this; they can be freely renamed.

#### 📝 index.md

"Index" is a web naming convention for referring to the "main" page of a particular folder.
The `index.md` file in the root of the repo is the landing/home page for your site.

Likewise, an `index.md` file in a sub-folder is the main page for that sub-folder.
Navigating to `yoursite.com/awards`, for example, would actually take you to `yoursite.com/awards/index.html`, generated from `/awards/index.md`.

#### 📁 /_data/ 📝 research-input.yml

Where you input your papers for the [[research list component | Research List Component]].

```yaml
```

#### 📁 /_data/ 📝 resources.yml

Where you input your resources for the [[resource list component | Resource List Component]].

```yaml
```

#### 📁 /_members

Where your team member bios go.
Each file will automatically generate its own page according to its filename.
A file with the name `alex-lee.md` will generate a page at `yoursite.com/memebers/alex-lee`.

```markdown
```

#### 📁 /_post

Where your blog posts go.
Each file will automatically generate its own page according to its filename.

Name your post files in the format `YYYY-MM-DD-your-post-title.md`.
A file with the name `2020-04-26-intro-to-deep-learning` will generate a page at `yoursite.com/2020/04/26/intro-to-deep-learning`.

```markdown
```

#### 📁 /icons

A special folder for icons for when your site is bookmarked in a browser, added as an app shortcut on a phone, and shared on social media.
_These are important!_
Replace these images with variations of your own logo, taking care to match the size and cropping.
They can be transparent, but make sure they can be distinguished on any background, dark or light.

[realfavicongenerator.net](https://realfavicongenerator.net/) can help you generate all the necessary icon variations, but it goes overboard with its support for unused legacy browsers like Internet Explorer.
What's included in this template is a simplified subset that should work fine on all modern browsers.

**Note:** [`/_includes/icons.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/icons.html) and [`/icons/site.webmanifest`](https://github.com/greenelab/lab-website-template/blob/main/icons/site.webmanifest) assume this folder is called `/icons`.


#### 📁 /images

A default folder to hold all your site's images.
You can organize and place your images however you want though.
For example, you could put photos of your team in `/team/photos/` and just refer to them like `team/photos/anna-sun.jpg`.

#### 📝 _config.yml

The main Jekyll configuration for your site.
Contains important site-wide things like the site title, the site url, the default email/twitter/etc, the default background image, and more.

```markdown
```

#### 📝 start.sh

A convenient script to start and open the site on your computer.
From the folder where you cloned your website repo, run `./start.sh`.

#### 📝 build.sh

A convenient script to generate [[automatic citations | Automatic Citations]] on your computer.
From the folder where you cloned your website repo, run `./build.sh`.

## Advanced

Files and folders used by the template.
You might want to touch these if you want more customization, but make sure you know what you're doing.

**Note:** Liquid has [special syntax to trim whitespace](https://shopify.github.io/liquid/basics/whitespace/) on either side of Liquid tags.
Sometimes this matters, like when you have expressions on separate lines that might evaluate to blank, leading markdown to insert blank paragraphs, messing up layout.
We recommend only adding the trim syntax when you observe unwanted whitespace/paragraphs in your resulting site.

#### 📁 /_some-folder

Any sub-folder prefixed with a `_` will become a [collection](https://jekyllrb.com/docs/collections/).
You'll

## Under-the-hood

