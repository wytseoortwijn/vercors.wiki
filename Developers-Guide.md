# Updating the Viper Backend

This chapter discusses how to update the Viper modules within the VerCors repository. First of all, the VerCors repository is hosted in Git, while the repositories of the Viper project are hosted on Mercurial [here](https://bitbucket.org/viperproject) (Mercurial is a different version control system). In order to interact with the Mercurial repositories, we use the following Git extensions:
- [git-remote-hg](https://github.com/felipec/git-remote-hg), which is a bridge between Git and Mercurial. Once installed, it allows you to clone, fetch and push to and from Mercurial repositories as if they were Git ones.
- [git-subrepo](https://github.com/ingydotnet/git-subrepo), enabling you to clone an external repo into a subdirectory of your repo. The Viper modules in the VerCors repo, located under the `./viper` directory, are sub-repositories.

The advantage of using subrepo's to host the Viper modules inside VerCors is that changes done by Viper can quite easily be pulled into VerCors using Git. However, the disadvantage is that git-subrepo is rather limited in the amount of merge problems it is able to survive, which may make updating the Viper modules quite tricky. To somewhat ease these merging problems, an extra auxiliary Git repository is maintained [here](https://bitbucket.org/vercors) in Bitbucket for each of the Viper modules (these are private repositories; ask the developers if you require access). These auxiliary repositories are used as subrepo's in the VerCors project, rather than directly using the official Viper repositories. Updating the Viper modules in VerCors therefore mainly consists of the following two steps:

1. Updating the auxiliary repositories for the Viper modules. The following section explains how to do this. These updates are not done using git-subrepo, but rather by using standard Git, since it has better merging support.
2. Inside the VerCors repository, the sub-repo's for the (auxiliary) Viper modules should be pulled and updated using git-subrepo.

## Updating the Auxiliary Viper Modules
First you must clone the "viper-api-git" module: `git clone git@bitbucket.org:vercors/viper-api-git.git viper-api`. Make sure not to forget the `viper-api` part; we need the repo to be cloned in a directory named `./viper-api`. Then you need to do the following steps to update the Silver, Silicon and Carbon modules. Make sure that, when cloning these repositories, you do so in the same directory as where you've cloned "viper-api-git".

### Updating Silver
1. Clone the auxiliary Silver module: `git clone git@bitbucket.org:vercors/silver-git.git silver`. Make sure not to forget the `silver` part at the end.
2. Add the official Silver repository as a remote: `git remote add upstream hg::ssh://hg@bitbucket.org/viperproject/silver`.
3. Switch to the VerCors branch: `git checkout vercors`.
4. Fetch all changes from the official Silver repository: `git fetch upstream`.
5. Merge all the changes you just fetched: `git merge upstream/master`. It is quite likely that merge conflicts occur that need to be resolved manually. There are numerous ways to do this; if you do not know how to resolve merge conflicts, try to find some information on how to use the `git mergetool` command.
6. Test whether the Silver module can still be build after the merge by running `sbt clean`, followed by `sbt compile`. If you encounter building errors, which is quite likely, you must resolve those first before continuing. These building errors are most likely to occur in files inside the `src/main/scala/viper/api` directory (the `viper.api` package), which contains the API code that glues VerCors to (the Silver module of) Viper. It may be helpful to use Eclipse for fixing errors; see the manual on how to establish this.
7. Commit all the files that you have changed using `git add -u`, followed by `git commit` (thereby adding some message) and `git push` (note, we should later do this via pull requests instead).

### Updating Silicon
1. Clone the auxiliary Silicon module: `git clone git@bitbucket.org:vercors/silicon-git.git silicon`. Make sure not to forget the `silver` part at the end.
2. Add the official Silver repository as a remote: `git remote add upstream hg::ssh://hg@bitbucket.org/viperproject/silicon`.
3. Switch to the VerCors branch: `git checkout vercors`.
4. Fetch all changes from the official Silicon repository: `git fetch upstream`.
5. Merge all the changes you just fetched: `git merge upstream/master`. It is quite likely that merge conflicts occur that need to be resolved manually.
6. Test whether the Silicon module can still be build after the merge by running `sbt clean`, followed by `sbt compile`. If you encounter building errors, which is quite likely, you must resolve those first before continuing. If you experience problems, take a look at the `README.md` file of Silicon, as it explains how Silicon should be build. In particular, the current version of Silicon (at the time of writing) requires you to make a symbolic link to the Silver directory.
7. After having a successful build, commit all changes.

### Updating Carbon
1. Clone the auxiliary Carbon module: `git clone git@bitbucket.org:vercors/carbon-git.git carbon`. Make sure not to forget the `carbon` part at the end.
2. Add the official Carbon repository as a remote: `git remote add upstream hg::ssh://hg@bitbucket.org/viperproject/carbon`.
3. Switch to the VerCors branch: `git checkout vercors`.
4. Fetch all changes from the official Carbon repository: `git fetch upstream`.
5. Merge all the changes you just fetched: `git merge upstream/master`. It is quite likely that merge conflicts occur that need to be resolved manually.
6. Test whether the Carbon module can still be build after the merge by running `sbt clean`, followed by `sbt compile`. If you encounter building errors, resolve those first. If you experience problems here, take a look at the build instructions for Carbon in the `README.md` file.

## Merging the auxiliary repos in VerCors
In the previous steps you have updated the auxiliary Viper repositories. These steps will guide you to integrate these auxiliary repos in the VerCors project.
1. While inside the VerCors repo with a console, first make a new branch for the viper update: `git checkout viperupdate`.
2. Make sure your new branch is up-to-date with the master branch of VerCors: `git fetch upstream`, `git merge upstream/master`.
3. It may be possible that there are _local_ changes to the subrepo's that are not yet in the Bitbucket modules. If this is the case, first run `git subrepo push --all` to push all local changes to Bitbucket. Note that this may lead to additional conflict handling. In general, try to make all updates to the VerCors/Viper connection in the Bitbucket modules to avoid additional complications.
4. Pull the updated subrepo's inside VerCors using `git subrepo pull --all`. If you happen to get merge conflicts, try to follow the steps suggested by the 'git subrepo' command, and resolve all merge conflicts using `git mergetool`.
5. Try to build VerCors using `ant clean`, followed by `ant`. Resolve any building errors you encounter. Also look for errors in the build process: sometimes Ant may output errors while the result of `ant` is 'build successful'. Look out for those; if you see _any_ errors _anywhere_, the build has failed!
