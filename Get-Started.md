## Start a copy of this template

1. [Make a GitHub account](https://github.com/join)
2. [Create a new repo under your account from this template](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template).
   We recommend naming your repository something like `your-lab-website` to avoid confusion with the template itself.
   Leave `Include all branches` unchecked.

![Don't fork!](https://user-images.githubusercontent.com/8326331/102901215-5b45ea80-443b-11eb-9943-a2556e492090.png)

## Edit your site with GitHub

1. [[Find the item you want to edit | Basic Editing]]
2. [Edit the item through the GitHub website interface](https://docs.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository)

## Edit your site on your computer

1. [[Find the item you want to edit | Basic Editing]]
2. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
3. [Clone your repo to your computer](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository)
4. Edit the item on your computer with your favorite [text editor](https://code.visualstudio.com/)
5. [Commit the changes with Git](https://docs.github.com/en/github/managing-files-in-a-repository/managing-files-using-the-command-line)

## Preview and test changes on GitHub

1. [Make a Netlify account](https://app.netlify.com/signup) for your organization
2. [Hook up Netlify to your repo](https://docs.netlify.com/configure-builds/get-started/#basic-build-settings)
3. [Set the deploy notifications you want](https://docs.netlify.com/site-deploys/notifications/).
A bunch are enabled by default.
We recommend deleting them all, then adding just `GitHub commit status → Deploy Preview succeeded`, `GitHub commit status → Deploy Preview failed`, `GitHub pull request comment → Deploy Preview succeeded`, and `GitHub pull request comment → Deploy Preview failed`.
With these, when you open or update a PR, Netlify will post a comment with a link to the preview and its status, and also add a [check](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-required-status-checks)/[status](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-status-checks) for the preview.
4. [Make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to your repo, and a live preview website of the changes will be automatically built and shown in the pull request according to your notifications.

Plus special steps for [[generating citations | Basic Editing#on-github]].

## Preview and test changes on your computer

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

See [this post](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository) about pulling upstream changes from a template repository.