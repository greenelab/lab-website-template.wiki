## Set up your site

#### Basic setup

1. [Make a GitHub account](https://github.com/join)
2. Start your copy of this template in one of two ways:
    1. [Create a new repo from this template under your account](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template) with the <img src="https://user-images.githubusercontent.com/8326331/106949308-c4877180-66fa-11eb-9300-9468cb8a6aaa.png" height="20px" alt="Use this template"/> button (leave `Include all branches` unchecked), if you want a fresh copy of the template and a clean break
    2. [Make a fork of this repo under your account](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) with the <img src="https://user-images.githubusercontent.com/8326331/106949309-c4877180-66fa-11eb-86fd-d0a2741e49d0.png" height="20px" alt="Fork"/> button, if you want to more easily [update your template version](#update-the-template) and you're okay with having the [the development of this template](https://github.com/greenelab/lab-website-template/commits/main) in your [commit history](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History)
3. [Name your repo](https://docs.github.com/en/github/administering-a-repository/renaming-a-repository) something like `your-lab-website` to avoid confusion with the template itself
4. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your repo to allow automatic citations
5. [Enable GitHub Pages](https://docs.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) on your repo with the default settings (`main` and `/root`)
6. Your site should be live, and [GitHub should say something](https://docs.github.com/assets/images/help/pages/click-pages-url-to-preview.png) like `✔️ Your site is published at https://your-lab.github.io/your-lab-website`
7. [Change your site's url](#set-up-your-url) if you want to

#### Set up your url

There are a few choices you have for what url your site appears at.

|                                     | **Url**                                       | `baseurl`           |
|-------------------------------------|-----------------------------------------------|---------------------|
| **GitHub "project" site**           | `https://your-lab.github.io/your-lab-website` | `/your-lab-website` |
| **GitHub "user/organization" site** | `https://your-lab.github.io/`                 | `/` or `""`         |
| **Custom url/domain**               | `https://your-lab.com/`                       | `/` or `""`         |

To set this up, follow these one-time steps:

1. Choose which url above you like best
2. Set the `baseurl` field in [[your site configuration | Basic Editing#config-file]] accordingly
3. [Publish the changes](#edit-your-site).

#### Additional steps

If you followed the [basic setup](#basic-setup), you'll have a **project site** by default, where `your-lab-website` just refers to whatever you named your repo.
No additional steps required.

If you're doing a **user/organization site**, you have to specifically [rename your repo](https://docs.github.com/en/github/administering-a-repository/renaming-a-repository) to `your-lab.github.io` (where `your-lab` is your GitHub user or organization name) [per GitHub requirements](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages#types-of-github-pages-sites).

If you're doing a **custom url/domain**, you also have to follow the [instructions here](https://docs.github.com/en/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).
In summary:
  1. Purchase a domain name from a reputable service, such as Google Domains, Namecheap, etc.
  2. Point your domain name provider to GitHub Pages using an `A` record.
     This is slightly different for each company; they should have their own instructions on how to do it.
  3. Set the `custom domain` field in the settings of your repo (creates a `CNAME` file)

Having a custom url/domain, like [greenelab.com](https://greenelab.com), looks professional, is good for your brand, and is easy and cheap to set up.

#### Set up previews

When you or someone on your team wants to make changes to your website, you'll likely want a convenient way to 👁️ preview and ✏️ review the changes before publishing them.
To set this up, follow these one-time steps:

1. [Make a Netlify account](https://app.netlify.com/signup)
2. [Hook up Netlify to your website repo](https://www.netlify.com/blog/2016/09/29/a-step-by-step-guide-deploying-on-netlify/)
3. Set the site's `Publish directory` to `_site/`
4. Set the site's `Build command` to `sed -i 's/baseurl:.*/baseurl: ""/' _config.yaml && jekyll build`
5. [Set the deploy notifications you want](https://docs.netlify.com/site-deploys/notifications/).
  A bunch are enabled by default.
  We recommend deleting them all, then adding just:
    - `GitHub commit status → Deploy Preview succeeded`
    - `GitHub commit status → Deploy Preview failed`
    - `GitHub pull request comment → Deploy Preview succeeded`
    - `GitHub pull request comment → Deploy Preview failed`  

Now, when you open or update a pull request on GitHub with any of [the workflows below](#edit-your-site), Netlify will post a comment on it with a link to the preview.

It will also put a [check](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-required-status-checks)/[status](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-status-checks) on the pull request that shows a big red warning if the changes cause the site to fail to compile for some reason.
You can use this to [prevent merging/publishing](https://docs.github.com/en/github/administering-a-repository/managing-a-branch-protection-rule) when the changes fail.

## Edit your site

First, [[find the items you need to edit | Basic Editing]] to make the changes you want.
Then, choose the workflow that best suits you:

#### On GitHub

1. [Edit an item through the GitHub website interface](https://docs.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository)
2. Choose _"Commit directly to the `main` branch"_ to publish your changes immediately, **OR** choose _"create a new branch and start a pull request"_ to preview your changes before merging and publishing them

This workflow is the easiest and requires no installation, but only allows changing 1 file at a time and usually isn't as nice as working in a good [text editor](https://code.visualstudio.com/) that has syntax highlighting, more advanced controls, etc.

#### On your computer

1. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. Decide how you'll be making changes:
    1. Make changes directly to the `main` branch of your website repo (_publishes changes immediately_)
    2. Make changes to another branch (e.g. `add-sarah-bio`) of your website repo (_allows previewing changes before publishing_)
    3. Make changes to a fork of your website repo (_allows previewing changes before publishing_)
3. If using a fork, **[enable GitHub actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on the fork BEFORE opening the pull request** to allow automatic citations
4. [Clone](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the repo to your computer
5. Edit the cloned site on your computer with your favorite [text editor](https://code.visualstudio.com/)
6. [Commit and push the changes with Git](https://docs.github.com/en/github/managing-files-in-a-repository/managing-files-using-the-command-line)
7. If working from a branch or fork, [make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to your main website repo, preview the changes, and merge when ready to publish

This approach requires installing and experience with Git, but is usually easier for larger edits.

## Update the template

Here's how to update your site to the latest version of the template.

If your repo says `generated from greenelab/lab-website-template`, see [this post](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository) about pulling upstream changes from a template repository.
**Requires manually resolving merge conflicts**.

If your repo says `forked from greenelab/lab-website-template`, see [this article](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) about syncing a fork.
**Allows automatic merging**, though occasionally a few items will still need to be resolved manually.
