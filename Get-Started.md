## Start your copy

To start a **fresh copy** of the template as a starting point for your website:

1. [Make a GitHub account](https://github.com/join)
2. [Create a new repo from this template under your account](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template) with the <img src="https://user-images.githubusercontent.com/8326331/106949308-c4877180-66fa-11eb-9300-9468cb8a6aaa.png" height="20px" alt="Use this template"/> button.
   Name your repository something like `your-lab-website` to avoid confusion with the template itself.
   Leave `Include all branches` unchecked.
3. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your repo

**Alternatively**, if you want to more easily [update your template version](#update-the-template) and you're okay with having the [the development of this template](https://github.com/greenelab/lab-website-template/commits/main) in your [commit history](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History):

1. [Make a GitHub account](https://github.com/join)
2. [Make a fork of this repo under your account](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) with the <img src="https://user-images.githubusercontent.com/8326331/106949309-c4877180-66fa-11eb-86fd-d0a2741e49d0.png" height="20px" alt="Fork"/> button
3. [Rename your fork repo](https://docs.github.com/en/github/administering-a-repository/renaming-a-repository#:~:text=On%20GitHub%2C%20navigate%20to%20the,Click%20Rename.).
  Name your repository something like `your-lab-website` to avoid confusion with the template itself.
4. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your fork

## Set up previews

When you or someone on your team wants to make changes to your website, you'll likely want a convenient way 👁️ preview and ✏️ review the changes before publishing them.
To set this up, follow these one-time steps:

1. [Make a Netlify account](https://app.netlify.com/signup) for your organization
2. [Hook up Netlify to your repo](https://docs.netlify.com/configure-builds/get-started/#basic-build-settings)
3. [Set the deploy notifications you want](https://docs.netlify.com/site-deploys/notifications/).
  A bunch are enabled by default.
  We recommend deleting them all, then adding just:
    - `GitHub commit status → Deploy Preview succeeded`
    - `GitHub commit status → Deploy Preview failed`
    - `GitHub pull request comment → Deploy Preview succeeded`
    - `GitHub pull request comment → Deploy Preview failed`  

Now, when you open or update a pull request on GitHub with any of [the workflows below](#edit-your-site), Netlify will post a comment on it with a link to the preview and a pull request [check](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-required-status-checks)/[status](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-status-checks).

## Edit your site

First, [[find the items you need to edit | Basic Editing]] to make the changes you want.
Then, choose the workflow that best suits you.

#### Simple

1. [Edit an item through the GitHub website interface](https://docs.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository)
2. Choose _"Commit directly to the `main` branch"_ to publish your changes immediately, **OR** choose _"create a new branch and start a pull request"_ to preview your changes before merging and publishing them

This workflow is the easiest and requires no installation, but only allows changing 1 file at a time and usually isn't as nice as editing in a good [text editor](https://code.visualstudio.com/) that has image previews, syntax highlighting, etc.

#### Basic

1. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. Decide how you'll be making changes:
    1. Make changes directly to the `main` branch of your website repo. Publishes changes immediately.
    2. Make changes to another branch (e.g. `add-sarah-bio`) of your website repo. Allows previewing changes before publishing.
    3. Make changes to a fork of your website repo. Allows previewing changes before publishing.
3. If using a fork, **[enable GitHub actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on the fork BEFORE opening the pull request**
4. [Clone](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the repo to your computer
5. Edit the cloned site on your computer with your favorite [text editor](https://code.visualstudio.com/)
6. [Commit and push the changes with Git](https://docs.github.com/en/github/managing-files-in-a-repository/managing-files-using-the-command-line)
7. If working from a branch or fork, [make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to your main website repo, preview the changes, and merge when ready to publish

This approach requires installing and experience with Git, but is usually easier for larger edits.

## Publish your site

1. In the [[config file | Basic Editing#config-file]], set `baseurl` to a `/` and whatever you named your site repo, e.g. `/your-lab-website`
2. [Turn on GitHub Pages](https://docs.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) in the settings of your repo
3. Your site should be live within a minute or two
4. Go where GitHub shows you that your site is published.
   If you haven't set up a custom domain, it should be at e.g. `https://your-lab.github.io/your-lab-website/` by default.

## Hook up a custom domain

Having a custom domain, like `greenelab.com`, is good for your brand and a professional look, and is easy and cheap to set up.

1. Follow the [instructions here](https://docs.github.com/en/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).
   In summary:
    1. Purchase a domain name from a reputable service, such as Google Domains, Namecheap, etc.
    2. Point your domain name provider to GitHub Pages using an `A` record.
       It's slightly different for each company, so they should have their own instructions on how to do this.
    3. Set the custom domain field in the settings of repo repo.
2. In the [[config file | Basic Editing#config-file]], set `baseurl` to `""` to make the template assume that the root of your site is at `your-new-domain.com/` instead of, for example, `your-lab.github.io/your-lab-website`.

## Update the template

Here's how to update your site to the latest version of the template.

If your repo says `generated from greenelab/lab-website-template`, see [this post](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository) about pulling upstream changes from a template repository.
**Requires manually resolving merge conflicts**.

If your repo says `forked from greenelab/lab-website-template`, see [this article](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) about syncing a fork.
Allows you to automatically merge upstream changes.
