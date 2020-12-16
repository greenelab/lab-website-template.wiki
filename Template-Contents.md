### Yours

Files and folders you should touch.

<details>
<summary>📁 /some-folder</summary>

Any sub-folder you create in your repo will create a sub-folder in the resulting site.
For example, if you create a folder named `/awards` and put an `index.md`† file in it, and you will now have a page at `yoursite.com/awards`.
The separate pages built into this template (`/blog`, `/contact`, `/research`, `/resources`, `/team`) are just a side effect of this; they can be freely renamed.

† _index_ is a web naming convention for referring to the "main" page of a particular folder.
For example, navigating to `yoursite.com/awards` actually takes you to `yoursite.com/awards/index.html` (generated from `/awards/index.md`).
</details>

<details>
<summary>📁 /_data/ 📝 research-input.yml</summary>
</details>

<details>
<summary>📁 /_data/ 📝 resources.yml</summary>
</details>

<details>
<summary>📁 /_members</summary>
</details>

<details>
<summary>📁 /_post</summary>
</details>

<details>
<summary>📁 /icons</summary>
</details>

<details>
<summary>📁 /Images</summary>
</details>

<details>
<summary>📝 _config.yml</summary>
</details>

<details>
<summary>📝 404.md</summary>
</details>

<details>
<summary>📝 index.md</summary>
</details>

<details>
<summary>📝 start.sh</summary>
</details>


### Your files and folders

Files and folders to be edited by you.

- `/blog`, `/contact`, etc - A sub-folder to create in the resulting site, eg `yoursite.com/blog`.
  You can name a folder anything you want, put an `index.md` in it, and link to it like any other page.
- `/_data` - A place to put large, ordered lists of data that don't need individual generated pages.
  Your `research` and `resources` content live here.
- `/_members` - Where your team member bios go.
  Member bios can include a photo, role (researcher/programmer/etc), group (current/alumni/etc), and social media links.
  Each file will automatically generate its own page.
- `/_posts` - Where your blog posts go.
  Name your post files in the format `YYYY-MM-DD-your-post-title.md`.
  Each file will automatically generate its own page.
- `/icons` - Icons for when your site is bookmarked in a browser, added as an app shortcut on a phone, and shared on social media.
  These are important!
  Replace these images with variations of your own logo, taking care to match the size and cropping.
  They can be transparent, but make sure they can be distinguished on any background, dark or light.
  [realfavicongenerator.net](https://realfavicongenerator.net/) can help you generate all the necessary icon variations, but it goes overboard with its support for unused legacy browsers like Internet Explorer.
  What's included in this template is a simplified subset that works fine on all of the most common modern browsers.
- `/images` - A default folder to hold all your site's images.
  You can organize and place your images however you want though.
  For example, you could put photos of your team in `/team/photos/` and just refer to them like `team/photos/anna-sun.jpg`.
- `_config.yml` - The main Jekyll configuration for your site.
  Contains important site-wide things like the site title, the site url, the default email/twitter/etc, the default background image, etc.
- `404.md` - A fallback page for when a user goes to a page that doesn't exist on your site.
- `index.md` - The landing/"home" page for your site.
- `start.sh` - A convenient script to start and open the site on your computer.
  Run like `./start.sh`.

#### General editing notes

- Naming a file `index` is a web convention for referring to the "main" page of a particular folder.
  For example, `yoursite.com/join` actually takes you to `/join/index.html` (generated from `/join/index.md`), and `yoursite.com` takes you to the root `index.html` (generated from `index.md`).

- Liquid has [special syntax to trim whitespace](https://shopify.github.io/liquid/basics/whitespace/) on either side of Liquid tags.
  Sometimes this matters, like when you have expressions on separate lines that might evaluate to blank, leading markdown to insert blank paragraphs, messing up layout.
  We recommend only adding the trim syntax when you observe unwanted whitespace/paragraphs in your resulting site.

### Template files and folders

Files and folders used by the template.
You might want to touch these if you want more customization, but make sure you know what you're doing.

- `.github` - Files related to GitHub Actions.
  This template uses GitHub Actions to help [build the research page](#automatic-citations).
- `/_includes` - Reusable, small snippets of HTML that can take parameters, aka _components_.
  See `index.md` for which ones you are meant to use.
  Notably, see `header.html` to change the links that appear in the header on every page.
- `/_layouts` - Templates that all pages are built upon.
  See `member.html` and `post.html` to change how the individual team member and blog post pages look.
- `/css` - Sass styles that determine how the site looks.
  Notably, see `variables.scss` to change things like site-wide colors and fonts.
  If you need to add your own custom styles, make a new `.scss` file here and make sure to list it in `/_includes/styles.html`.
- `/js` - JavaScript "plugins" that add interactive features to the site, such as tooltips.

### Under-the-hood files and folders

Files and folders used internally by Jekyll or other tools in the setup.
You should never need to touch these.

- `/_site` - The "compiled" output of the entire Jekyll site.
  Changes to it will get overwritten every time the site is rebuilt.
  This folder is also what GitHub reads to make the GitHub Pages site.
- `/.jekyll-cache` - Cache so that Jekyll can build and re-build the site quickly.
- `.gitignore` - Files to not be tracked/included in your site's repo.
- `debug.log` - Jekyll outputs this log when something goes wrong compiling the site.
- `Gemfile` and `Gemfile.lock` - Files that specify the package dependencies of the project.
  Similar to `package.json` and `package-lock.json` in `npm`.