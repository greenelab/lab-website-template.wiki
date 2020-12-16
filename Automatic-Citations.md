Automatic citations work a little bit different than the rest of the template.
Instead of typing out your citation manually, you just provide an identifier like a doi.
And instead of Jekyll automatically building them, we need to run a special script just for the citations.

This page walks you through the process of getting automatic citations working.

## Input your papers

Input the papers you want to be available on your site in [`/_data/research-input.yml`](https://github.com/greenelab/lab-website-template/wiki/Template-Contents#-_data--research-inputyml).

## Generate citations

To generate citations automatically, we need to run a special Python script in `/_data/build-research.py`.
The script uses [Manubot](https://manubot.org/) to generate a citation for each of your papers and exports the result.

#### On GitHub

Here's how to have GitHub run the script for you so you can conveniently preview and test changes to your papers on the GitHub website.

1. [Enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on your main website repo
2. If making changes from a fork† of your main website repo, [enable GitHub Actions](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/disabling-or-limiting-github-actions-for-a-repository) on the fork as well
3. Add or change the desired papers in `/_data/research-input.yml`
4. [Make a pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)† with the changes 
5. GitHub should automatically run the Python script
6. Citations will be automatically generated and output to `/_data/research-output.yml`
7. GitHub should automatically commit the output file onto your pull request
8. The _research list_ component will now (in [pull request previews](#previewing-and-testing-changes-on-the-github-website) and when you merge the pull request) show the updated list of papers

† When possible, make pull requests from branches on your main website repo rather than from forks of it.
GitHub Actions still has certain [quirks](https://github.com/stefanzweifel/git-auto-commit-action/issues/117) and [limitations](https://github.com/stefanzweifel/git-auto-commit-action#using-the-action-in-forks-from-public-repositories) with forks, so theses processes will be more reliable with branches.

#### On your computer

Here's how to run the script manually so you can preview and test changes to your papers on your computer.

1. [Install Python](https://www.python.org/downloads/)
2. [Install pip](https://pip.pypa.io/en/stable/installing/)
3. [Install Manubot](https://github.com/manubot/manubot#installation)
4. Add or change the desired papers in `/_data/research-input.yml`
5. Run `./build.sh`, which will run the Python script
6. Citations will be automatically generated and output to `/_data/research-output.yml`
7. The _research list_ component will now show the updated list of papers

## Display your papers

Any page or section where you want your list of papers to show up, put a [[research list component | Components#research-list]]
