## Set up your site

To set up the basics of your site, follow these one-time instructions:

1. [Make a GitHub account](https://github.com/join).
2. Start your copy of this template in one of two ways:
    1. [**Generate** a new repo from this template under your account](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template) with the <img src="https://user-images.githubusercontent.com/8326331/106949308-c4877180-66fa-11eb-9300-9468cb8a6aaa.png" height="20px" alt="Use this template"/> button (leave `Include all branches` unchecked), if you want a fresh copy of the template and a clean break.
    2. [**Fork** this repo under your account](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) with the <img src="https://user-images.githubusercontent.com/8326331/106949309-c4877180-66fa-11eb-86fd-d0a2741e49d0.png" height="20px" alt="Fork"/> button, if you want to more easily [update your template version](#update-the-template) and you're okay with having the [the development of this template](https://github.com/greenelab/lab-website-template/commits/main) in your repo's commit and actions history.
3. Name your repo something like `your-lab-website` (to avoid confusion with the template itself).
4. Make sure ["template repository"](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository) is OFF in your repo settings (so people don't accidentally use it as a template or confuse it with Lab Website Template itself).
5. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your repo (to allow automatic citations).
6. [Enable GitHub Pages](https://docs.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) on your repo with the default settings (to start hosting your site).
7. [Set up your site's url](#set-up-your-url) (**to ensure the template can work properly, ⚠️ NOT OPTIONAL**).
8. [Set up previews](#set-up-previews) (if you want to be able to preview changes before publishing them).
9. Your site should be live!

## Edit your site

First, [[find the items you need to edit | Basic Editing]] to make the changes you want.
Then, choose the workflow that best suits you:

### On GitHub

This workflow is the easiest and requires no installation, but only allows changing 1 file at a time and usually isn't as nice as working in a good [text editor](https://code.visualstudio.com/) that has syntax highlighting, more advanced controls, etc.

1. [Edit an item through the GitHub website interface](https://docs.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository)
2. Choose _"Commit directly to the `main` branch"_ to publish your changes immediately, **OR** choose _"create a new branch and start a pull request"_ to preview your changes before merging and publishing them

### On your computer

This approach requires installing and experience with Git, but is usually easier for larger edits.

1. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Decide how you'll be making changes:
    1. Make changes directly to the `main` branch of your website repo (_publishes changes immediately_).
    2. Make changes to another branch (e.g. `add-sarah-bio`) of your website repo (_allows previewing changes before publishing_).
    3. ~Make changes to a fork of your website repo (_allows previewing changes before publishing_).~ Unfortunately, ⚠️ **making changes from a fork is [not supported](https://github.com/greenelab/lab-website-template/issues/110)**, due to GitHub security limitations.
3. [Clone](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the repo to your computer.
4. Edit the cloned site on your computer with your favorite [text editor](https://code.visualstudio.com/).
5. [Commit and push the changes with Git](https://docs.github.com/en/github/managing-files-in-a-repository/managing-files-using-the-command-line).
6. If working from a branch, [make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to your main website repo, preview the changes, and merge when ready to publish.

## Set up your url

⚠️ **This is not optional, even if you don't want a custom url.
It is required for your website to appear and behave correctly.
Failing to do this can cause unexpected problems, like [non-working links, build errors, and site appearing plain/un-styled](https://github.com/greenelab/lab-website-template/issues?q=is%3Aissue+baseurl).**

### Choices

There are a few choices you have for where your live site appears:

| Type of site |  Rename your repo... | Url you get... | Set `baseurl` to... |
|-|-|-|-|
| [GitHub "project site"](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages#types-of-github-pages-sites)           | e.g. `your-lab-website` | `https://your-lab.github.io/your-lab-website` | `/your-lab-website` |
| [GitHub "user/organization site"](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages#types-of-github-pages-sites) | Must be `your-lab.github.io` | `https://your-lab.github.io/` | `""` (empty string) |
| [Custom domain](https://docs.github.com/en/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain) | e.g. `your-lab-website` | e.g. `https://your-custom-domain.com/` | `""` (empty string) |

(where `your-lab` is your GitHub user/organization name)

Choose which option you like the best, then:

1. [Rename your repo](https://docs.github.com/en/github/administering-a-repository/renaming-a-repository) accordingly.
2. Set the `baseurl` field in [[your site configuration | Basic Editing#config-file]] accordingly.
3. [Publish the changes](#edit-your-site).

`baseurl` tells the template what directory, relative to the root, your site is being hosted from.
Basically, this is the part of the url that is _after_ the domain but _before_ the sub-pages on your site, like `https://some-domain.com/BASEURL/about-page`.

### Custom domain

Purchasing a custom domain is highly recommended.
It looks professional, it's easier to remember and type, and it's easy and cheap to set up (`.com`s are usually only about $10 per year).

To setup a custom domain, follow the instructions above accordingly, then follow the [instructions here](https://docs.github.com/en/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).
In summary:

1. Purchase a domain name from a reputable service.
2. Point your domain name provider to GitHub Pages using an `A` record.
   This is slightly different for each company; they should have their own instructions on how to do it.
3. Set the `custom domain` field in the settings of your repo (automatically creates a `CNAME` file).

## Set up previews

When you or someone on your team wants to make changes to your website, you'll likely want a convenient way to 👁️ preview and ✏️ review the changes before publishing them.
To set this up, follow these one-time instructions:

1. [Make a Netlify account](https://app.netlify.com/signup).
2. [Hook up Netlify to your website repo](https://www.netlify.com/blog/2016/09/29/a-step-by-step-guide-deploying-on-netlify/).
3. Set Netlify's `Publish directory` to `_site/` (the directory where your built site outputs to).
4. Set Netlify's `Build command` to `sed -i 's/baseurl:.*/baseurl: ""/' _config.yaml && jekyll build` (to automatically set `baseurl` to `""` before building on Netlify, because Netlify previews are always hosted at root).
5. [Set the Netlify notifications you want](https://docs.netlify.com/site-deploys/notifications/).
  A bunch are enabled by default.
  We recommend [deleting them all](https://gist.github.com/vincerubinetti/1c9a97cccce165a8ff246a98aedce0ba), then adding just:
    - `GitHub commit status → Deploy Preview succeeded`
    - `GitHub commit status → Deploy Preview failed`
    - `GitHub pull request comment → Deploy Preview succeeded`
    - `GitHub pull request comment → Deploy Preview failed`  

Now, when you open or update a pull request on GitHub, Netlify will post a comment on it with a temporary link specific to that pull request that shows the site with the new changes (i.e. how your live site will look after the pull request is merged).

It will also put a [check](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-required-status-checks)/[status](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-status-checks) on the pull request that shows a big red warning if the changes cause the site to fail to compile for some reason.
You can use this to [prevent merging/publishing](https://docs.github.com/en/github/administering-a-repository/managing-a-branch-protection-rule) when the changes fail.

## Update the template

If you've already created your website with the template, and the template has since changed, here's how to update your site to the latest version of the template.

If your repo was [generated](#set-up-your-site) from the template, see [this post](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository) about pulling upstream changes from a template repository.
**Requires manual merging** (because there is no shared commit history between the two repos).

If your repo was [forked](#set-up-your-site) from the template, see [this article](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) about syncing a fork.
**Allows automatic merging**, though some items will still need to be resolved manually.
