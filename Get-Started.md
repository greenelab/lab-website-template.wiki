## Start your copy

There are two ways to start your own copy of this template, each with pros and cons:

#### Use This Template

<img src="https://user-images.githubusercontent.com/8326331/106949308-c4877180-66fa-11eb-9300-9468cb8a6aaa.png" height="30px" alt="Use this template"/>

1. [Make a GitHub account](https://github.com/join)
2. [Create a new repo under your account from this template](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template).
   We recommend naming your repository something like `your-lab-website` to avoid confusion with the template itself.
   Leave `Include all branches` unchecked.

This approach more closely matches the intent of this tool.
Your website uses it as a starting point, but otherwise makes a clean break.
You get a clean commit history, without [the development history of this template](https://github.com/greenelab/lab-website-template/commits/main), which you don't need.
The downside though is that it's harder to [update your website when this template gets updated](#update-your-site-when-this-template-gets-updated).

#### Fork

<img src="https://user-images.githubusercontent.com/8326331/106949309-c4877180-66fa-11eb-86fd-d0a2741e49d0.png" height="30px" alt="Fork"/>

1. [Make a GitHub account](https://github.com/join)
2. [Make a fork of this repo under you account](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo)
3. [Rename your fork repo](https://docs.github.com/en/github/administering-a-repository/renaming-a-repository#:~:text=On%20GitHub%2C%20navigate%20to%20the,Click%20Rename.).
  We recommend naming your repository something like `your-lab-website` to avoid confusion with the template itself.

This approach makes it easier to [update your website when this template gets updated](#update-your-site-when-this-template-gets-updated) (though still requires command line usage).
The downsides though is that it doesn't really match the intent of the tool.
It allows actions that aren't needed, like being able to push changes to the template itself, and it includes [the development history of this template](https://github.com/greenelab/lab-website-template/commits/main), which you don't need.

## Edit your site

#### On GitHub

1. [[Find the item you want to edit | Basic Editing]]
2. [Edit the item through the GitHub website interface](https://docs.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository)

This approach is easy and convenient, but it also only lets you make changes to your live site directly (i.e. the `main` branch).

#### On your computer

1. [[Find the item you want to edit | Basic Editing]]
2. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
3. [Clone your repo to your computer](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository)
4. Edit the item on your computer with your favorite [text editor](https://code.visualstudio.com/)
5. [Commit the changes with Git](https://docs.github.com/en/github/managing-files-in-a-repository/managing-files-using-the-command-line)

This approach allows you to make changes directly to your live site (i.e. the `main` branch), or make draft/suggested changes (i.e. [pull requests](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)) before going live.

## Preview and test changes

If you want to see your changes before they get published to your live site, you can follow these approaches.
If you like to live on the edge and don't care about this, you can skip to the next section [publishing your site](#publish-your-site).

#### On GitHub

1. [Make a Netlify account](https://app.netlify.com/signup) for your organization
2. [Hook up Netlify to your repo](https://docs.netlify.com/configure-builds/get-started/#basic-build-settings)
3. [Set the deploy notifications you want](https://docs.netlify.com/site-deploys/notifications/).
A bunch are enabled by default.
We recommend deleting them all, then adding just `GitHub commit status → Deploy Preview succeeded`, `GitHub commit status → Deploy Preview failed`, `GitHub pull request comment → Deploy Preview succeeded`, and `GitHub pull request comment → Deploy Preview failed`.
With these, when you open or update a PR, Netlify will post a comment with a link to the preview and its status, and also add a [check](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-required-status-checks)/[status](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-status-checks) for the preview.
4. [Make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to your repo, and a live preview website of the changes will be automatically built and shown in the pull request according to your notifications.

Plus special steps for [[generating citations | Basic Editing#on-github]].

#### On your computer

1. [Install Ruby](https://www.ruby-lang.org/en/documentation/installation/)
2. [Install RubyGems](https://rubygems.org/pages/download)
3. Open your command line
4. [Install Jekyll](https://jekyllrb.com/) by running `gem install bundler jekyll`
5. Go to the folder where you cloned your site, eg. `cd your-lab-website`
6. Start the site by running `./start.sh`
7. The site should automatically open in a browser.
   Any changes you make should automatically rebuild the site and refresh the page, except for changes to `_config.yml` which require re-running the start script.

Plus special steps for [[generating citations | Basic Editing#on-your-computer]].

## Publish your site

1. In the [[config file | Basic Editing#config-file]], set `baseurl` to a `/` and whatever you named your site repo, eg. `/your-lab-website`
2. [Turn on GitHub Pages](https://docs.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) in the settings of your repo
3. Your site should be live within a minute or two
4. Go where GitHub shows you that your site is published.
   If you haven't set up a custom domain, it should be at `https://your-lab.github.io/your-lab-website/` by default.

## Hook up a custom domain

Having a custom domain, like `greenelab.com`, is good for your brand and a professional look, and is easy and cheap to set up.

To set up a custom domain, follow the [instructions here](https://docs.github.com/en/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).
A summary of the instructions:

1. Purchase a domain name from a reputable service, such as Google Domains, Namecheap, etc.
2. Point your domain name provider to GitHub Pages using an `A` record.
   It's slightly different for each company, so they should have their own instructions on how to do this.
3. Set the custom domain field in the settings of the repo.

Then:

1. In the [[config file | Basic Editing#config-file]], set `baseurl` to `""` to make the template assume that the root of your site is at `your-new-domain.com/` instead of, for example, `your-lab.github.io/your-lab-website`.

## Update your site when this template gets updated

#### Use This Template

(If your repo says `generated from greenelab/lab-website-template`)

See [this post](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository) about pulling upstream changes from a template repository.
**Requires manually resolving merge conflicts**.

#### Fork

(If your repo says `forked from greenelab/lab-website-template`)

See [this article](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) about syncing a fork.
Allows you to automatically merge upstream changes.
