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

When you or someone on your team wants to make changes to your website, you'll likely want a convenient way review and preview the changes before publishing them.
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

First [[find the items you need to edit | Basic Editing]] to make the changes you want, then choose one of the following workflows that suits you best.

#### Simple

1. [Edit an item through the GitHub website interface](https://docs.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository)
2. Choose _Commit directly to the `main` branch_ to publish your changes immediately, **OR** choose _create a new branch and start a pull request_ to preview your changes before merging and publishing them

This workflow is the easiest and requires no installation, but only allows changing 1 file at a time and usually isn't as nice as editing in a good [text editor](https://code.visualstudio.com/) that has image previews, syntax highlighting, etc.

#### Basic

1. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. Choose where you'll be making changes:
    a. Make changes directly to the `main` branch of your website repo
    b. Make changes to another branch of your website repo, e.g. `add-sarah-bio`
    c. Make changes to a fork of your main website repo
3. If using a fork, **[enable GitHub actions on the fork BEFORE making the pull request](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository)**
3. [Clone](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the repo to your computer
4. Edit the cloned site on your computer with your favorite [text editor](https://code.visualstudio.com/)
5. [Commit and push the changes with Git](https://docs.github.com/en/github/managing-files-in-a-repository/managing-files-using-the-command-line)
6. If working from a branch or fork, [make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to your main website repo

This approach requires installing Git and basic knowledge of it, but is usually easier for larger edits.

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

If your repo says `generated from greenelab/lab-website-template`:

See [this post](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository) about pulling upstream changes from a template repository.
**Requires manually resolving merge conflicts**.

If your repo says `forked from greenelab/lab-website-template`:

See [this article](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) about syncing a fork.
Allows you to automatically merge upstream changes.

## Automatic Citations

To automatically generate citations for your research papers, we need to run a special Python script [`/_data/build-research.py`](https://github.com/greenelab/lab-website-template/blob/main/_data/build-research.py) to automatically fill in the authors, publisher, date, etc.
The script uses [Manubot](https://manubot.org/) to generate a citation for each paper, then exports the results.

#### On GitHub

Here's how to have GitHub run the script for you so you can conveniently preview and test changes to your papers on the GitHub website.

1. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your main website repo
2. If making changes from a fork† of your main website repo, [enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on the fork as well
3. Add or change the desired papers in `/_data/research-input.yaml`
4. [Make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)† with the changes 
5. GitHub should automatically run the Python script
6. Citations should be automatically generated and exported to `/_data/research-output.yaml`
7. GitHub should automatically commit the output file onto your pull request
8. The [[research list component | Components#research-list]] will now (in [[pull request previews | Get Started#on-github-1]] and when you merge the pull request) show the updated list of papers

† When possible, make pull requests from branches on your main website repo rather than from forks of it.
GitHub Actions still has certain [quirks](https://github.com/stefanzweifel/git-auto-commit-action/issues/117) and [limitations](https://github.com/stefanzweifel/git-auto-commit-action#using-the-action-in-forks-from-public-repositories) with forks, so theses processes will be more reliable with branches.

#### On your computer

Here's how to run the script manually so you can preview and test changes to your papers on your computer.

1. [Install Python](https://www.python.org/downloads/)
2. [Install pip](https://pip.pypa.io/en/stable/installing/)
3. [Install Manubot](https://github.com/manubot/manubot#installation)
4. Add or change the desired papers in `/_data/research-input.yaml`
5. Run `./build.sh`, which will run the Python script
6. Citations should be automatically generated and output to `/_data/research-output.yaml`
7. The [[research list component | Components#research-list]] will now show the updated list of papers

#### Citation Cache

If you have [hundreds of papers](https://greenelab.com/research/), generating the citations for all of them can take a while.
To save time, when going through the list of papers, the script skips ones that are already in the output (that have the same `id` field).
To clear this "cache", simply delete the output file.
Or if you want to re-generate the citation for a particular paper, find its entry in the output file and delete it.

**Note:** Even if a paper is skipped, [[any field you manually put in the input | Basic Editing#input-papers]] will still be copied over.

