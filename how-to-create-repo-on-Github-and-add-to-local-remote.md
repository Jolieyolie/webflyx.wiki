
Create a [new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) on GitHub called webflyx. Leave it completely blank, and make sure it's public (for now, you can always change it later).
    Authenticate your local Git configuration with your GitHub account. [Install](https://github.com/cli/cli#installation) the [GitHub CLI](https://cli.github.com/). One quick and easy installation method is to use [Webi](https://webinstall.dev/gh) by simply running:

curl -sS https://webi.sh/gh | sh

    Make sure you're authenticated by running this command to [login through your browser](https://docs.github.com/en/github-cli/github-cli/quickstart#prerequisites):

gh auth login

    Navigate back into your webflyx repo locally, it's going to be our "local" repo, you can forget about or delete webflyx-local if you want.
    [Add a remote](https://git-scm.com/docs/git-remote) to your webflyx repo that points to the GitHub repo you just created. That command should look something like this:

git remote add origin https://github.com/your-username/webflyx.git

Be sure to replace your-username with your actual GitHub username!

    Run git ls-remote to make sure the remote was added correctly.