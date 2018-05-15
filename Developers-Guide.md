# Updating the Viper Modules

This chapter discusses how to update the Viper modules within the VerCors repository. First of all, the VerCors repository is hosted in Git, while the repositories of the Viper project are hosted on Mercurial [here](https://bitbucket.org/viperproject) (Mercurial is a different version control system). In order to interact with the Mercurial repositories, we use the following Git extensions:
- [git-remote-hg](https://github.com/felipec/git-remote-hg), which is a bridge between Git and Mercurial. Once installed, it allows you to clone, fetch and push to and from Mercurial repositories as if they were Git ones.
- 