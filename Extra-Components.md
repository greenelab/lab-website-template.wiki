You probably won't need to use these components, as they're automatically used in the [[standard components | Components]] that you'll more commonly be using.

Unless noted otherwise, all parameters are optional and have graceful fallbacks.

## Card

A multi-size, flexible card with an image, a title link, text, and extra rows for special items such as tags.

Notably used in the [[research list component | Components#research-list]] and the [[resource list component | Components#resource-list]].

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
Can be text or another component obtained via [Liquid's capture function](https://shopify.github.io/liquid/tags/variable#capture).

## Tags

A list of tags as "chips" (colored pill shapes).

Notably used in the [[research list component | Components#research-list]], the [[resource list component | Components#resource-list]], the [[blog list component | Components#blog-list]], and the [[blog post layout | Customization#layouts]].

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

A social link icon.

Notably used in the [[footer component| Components#footer]] and [[member page layout | Customization#layouts]].

```markdown
{% include social-link.html type="email" link="specific-email@email.com" %}
{% include social-link.html type="twitter" link="specific_twitter_handle" %}
{% include social-link.html type="instagram" %}
```

**`type`**

Type of the link.
Determines the icon, tooltip text, and what is prepended to the link.
Look in [`/_includes/social-link.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/social-link.html) to see what types are included or to add your own.

If you add your own, you probably also want to update [`/_includes/footer.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/footer.html) and [`/_layouts/member.html`](https://github.com/greenelab/lab-website-template/blob/main/_layouts/member.html).

**`link`**

Url, email, or social media handle to link to.
Automatically prepended with the appropriate url based on `type`, e.g. `link="some_twitter_handle"` links to `https://twitter.com/some_twitter_handle`.
Defaults to the [[config file social media site-wide variables | Basic Editing#config-file]].

## Paper Link

A supplementary link to show for a paper, with icon and text.

Notably used in the [[research list component | Components#research-list]].

```markdown
{%
  include paper-link.html
  type="preprint"
  text="Preprint Version"
  link="https://greenelab.com/"
%}
```

**`type`**

Determines the icon and default text to show for the link.
Look in [/_includes/paper-link.html](https://github.com/greenelab/lab-website-template/blob/main/_includes/paper-link.html) to see what types are included or to add your own.

**`text`**

Text to show next to the icon.
Defaults to some generic text that matches `type`.

**`link`**

Url to link to.
Defaults to the url that [[Manubot | Basic Editing#generate-citations]] returns for the citation.

## Role

A team member role, with icon and text.

Notably used in the [[portrait component| Extra Components#portrait]] and [[member page layout | Customization#layouts]].

```markdown
{%
  include role.html
  type="phd"
  text=true
%}
```

**`type`**

Type of role.
Determines the icon, text, and tooltip text.
Look in [`/_includes/role.html`](https://github.com/greenelab/lab-website-template/blob/main/_includes/role.html) to see what types are included or to add your own.

**`text`**

Whether or not to show text next to the icon.
Defaults to `false`.

## Portrait

A portrait for a team member, with image, link, name, and role.

Notably used in the [[team list component | Components#team-list]].

```markdown
{%
  include portrait.html
  name="Tim Member"
  image="images/team/tim.jpg"
  link="members/tim-member"
  role="programmer"
%}
```

**`name`**

Name of the team member to show under the image.

**`image`**

Url to an image for the portrait.

**`link`**

Url to link to when clicking on the image or name.

**`role`**

See the [[role component | Extra Components#role]].