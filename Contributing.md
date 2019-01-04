# Contributing

## Getting Help

The developers hang out in the #bzflag channel on irc.freenode.net, which you can join with either a normal IRC client or [Freenode's web IRC client](https://webchat.freenode.net/?channels=bzflag).  There you will find the main website developers: blast and allejo.

## Reporting Bugs/Issues

The [issue tracker](https://github.com/BZFlag-Dev/bzflag.org/issues) can be used to report issues with the website.

## Contributing Changes

With Git and GitHub, contributing to a project is reasonably easy, but we'll try to walk you through best practices. This will allow you to work on multiple independent changes at the same time, keeping them in separate "topic branches". The example below assumes you want to contribute to the **redesign** branch and creates a new branch called **documentation/flags** in your fork.

1. You will need to fork our GitHub repository the first time you want to contribute changes. You can use this same fork for later changes. Sign in to your GitHub account, go to our [GitHub repository](https://github.com/BZFlag-Dev/bzflag.org), and click the Fork button.
1. Now that you have a fork of our code, you need to clone it to your computer so you can work on it. Run:<br /><code>git clone ht<span></span>tps://github.com/**YourUserName**/bzflag.org</code>
1. You will be working from within the `bzflag.org` directory from now on. Run:<br /><code>cd bzflag.org</code>
1. In order to later merge changes from our official repository, add an upstream remote:<br /><code>git remote add upstream ht<span></span>tps://github.com/BZFlag-Dev/bzflag.org</code>
1. Next, check out the upstream branch you are intending to submit changes to.<br><code>git checkout **redesign**</code>
1. **Do not** work directly in the branches that the official repository has created (such as master or redesign). Instead, create your own topic branch that describes the change you are trying to make. For instance, if you were trying to write additional flag documentation, your branch could be called **documentation/flags**. Create and checkout that new branch with:<br /><code>git checkout -b **documentation/flags**</code>
1. Now make changes to files and then <code>git add **FilesYouModified**</code> to stage the changes.
1. Once you have some changes staged, you can commit those changes to your local clone. An editor will appear where you can write a message that describes the changes you have made.<br /><code>git commit</code>
1. Once you have one or more commits applied to your branch, you can push these changes back up to your fork on GitHub.<br /><code>git push -u origin **documentation/flags**</code>
1. You can repeat the process of editing files, committing, and pushing until you are ready to submit your changes back to the official repository. For this, you would create a pull request (known as a PR) on GitHub. After creating a pull request, you can continue to push new changes to your branch and this will update the changes on the PR. GitHub provides a page that talks [about pull requests](https://help.github.com/articles/about-pull-requests/).

## Keeping your fork in sync

As new changes are pushed to the official BZFlag project repositories, your fork will become outdated.  The steps below will allow you to update your fork and bring in any new changes. The branches **redesign** and **documentation/flags** below are examples, with documentation/flags being a branch off of redesign. If you are working with another base branch, such as 2.4, or you want to update multiple branches in your fork, adjust as necessary.

1. Checkout the branch name matching the upstream branch you would like to update<br /><code>git checkout **redesign**</code>
2. Fetch upstream changes<br /><code>git fetch upstream</code>
3. Merge upstream changes into your fork<br /><code>git merge --ff-only upstream/**redesign**</code>
4. Push new changes to your fork<br /><code>git push origin **redesign**</code>
5. Checkout your branch you wish to merge changes into<br /><code>git checkout **documentation/flags**</code>
6. Rebase your branch against the branch it is based on<br /><code>git rebase **redesign**</code>
6. If there are any conflicts, you must resolve those.
7. Push the rebased branch<br /><code>git push --force origin **documentation/flags**</code>

## More Information

GitHub has some documentation and guides for forking GitHub repositories:
* <a href="https://help.github.com/articles/fork-a-repo/" rel="nofollow">Fork a repo</a>
* <a href="https://guides.github.com/activities/forking/" rel="nofollow">Forking projects</a>

There are various sites with tutorials and information about using Git:
* <a href="https://try.github.io/" rel="nofollow">Resources to learn Git (GitHub)</a>
* <a href="https://guides.github.com/" rel="nofollow">GitHub Guides</a>
* <a href="https://www.codecademy.com/learn/learn-git" rel="nofollow">Learn Git (Code Academy)</a>

There's also an online interactive site called <a href="https://learngitbranching.js.org/" rel="nofollow">Learn Git Branching</a>.
