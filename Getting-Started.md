# Setting up GitHub

You may find the following video useful:

[![Thumbnail for "Git, GitHub, & GitHub Desktop for beginners" by Coder Coder](https://user-images.githubusercontent.com/75234613/208066031-e661a003-5627-4d4b-9445-51bba47a3cb4.jpg](https://youtu.be/8Dd7KRpKeaE "Git, GitHub, & GitHub Desktop for beginners")

Essentially, Git is a version control software (VCS) and GitHub is a website that allows us to host our code online.

## Github Account

This account is required for you to collaborate and interact with our codebase. As all profiles and commits are **public**, we highly suggest choosing a professional handle and one that allows reviewers to clearly identify you.

You may also refer to [GitHub's exisiting guides and documentation](https://docs.github.com/en).

# Installing Prerequisite Software

You do not need to install both [Scoop](#scoop-for-windows) and [Homebrew](#homebrew-for-macos). Choose the relevant package manager for the operating system you are working on (Windows or MacOS).

> ❗ Make sure you install a package manager before the rest of the software to prevent unnecessary headaches.

## Scoop for Windows

You may refer to [Scoop documentation](https://scoop.sh/).

1. Open Windows Powershell by typing in the search bar:

![Screenshot of search bar](https://user-images.githubusercontent.com/75234613/208066069-f324e2a2-e0c8-4b36-8c13-893a5c60729a.png)

2. Copy and paste the following code into the command-line (this is optional if you are not running a remote script for the first time):

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

3. You may receive a prompt alerting you to the change in execution policy, answer yes to this with Y:

![Screenshot of execution policy change](https://user-images.githubusercontent.com/75234613/208066009-82519235-1f51-4700-ba56-65bb21e578e6.png)

4. Copy and paste the following code into the command-line:

```powershell
irm get.scoop.sh | iex
```

5. Wait for scoop to install

![Screenshot of scoop installation](https://user-images.githubusercontent.com/75234613/208066085-8a0f0a74-21ff-40fc-8a31-cc79c741b68f.png)

For the following software, you may use [scoop's search function](https://scoop.sh/) to search for the relevant installation commands (in the event that commands listed here are outdated).

![Screenshot of scoop search](https://user-images.githubusercontent.com/75234613/208066081-ea26703d-1f6e-4160-87b2-aaa4ae893a0d.png)

## Homebrew for MacOS

You may refer to the [Homebrew documentation](https://brew.sh/).

For the following software, you may use [homebrew's package browser](https://formulae.brew.sh/) to search for the relevant installation commands (in the event that commands listed here are outdated).

![Screenshot of homebrew search](https://user-images.githubusercontent.com/75234613/208066035-784ff72a-09ea-4337-b59f-f5d5d2a86e85.png)

## Git

[Git](https://git-scm.com/) is our VCS of choice.

For Windows scoop users, simply input the following in powershell:

```powershell
scoop install git
```

For MacOS homebrew users, simply input the following into the macOS terminal:

```macos
brew install git
```

## Go

A dependency for Hugo-extended.

[Go documentation](https://go.dev/doc/)

For Windows scoop users, simply input the following in powershell:

```powershell
scoop install go
```

For MacOS homebrew users, simply input the following into the macOS terminal:

```macos
brew install go
```

## Hugo-extended

This is the framework used for our website, without which you cannot render your webpage locally.

> ❗ We are using [hugo-extended](https://gohugo.io/documentation/), not base hugo.

For Windows scoop users, simply input the following in powershell:

```powershell
scoop install hugo-extended
```

For MacOS homebrew users, simply input the following into the macOS terminal:

```macos
brew install hugo
```

After installation, check your version of hugo with (for both Windows and macOS):

```powershell
hugo version
```

Ensure that your version of hugo includes `+extended` after its hash:

![Screenshot of hugo-extended hash](https://user-images.githubusercontent.com/75234613/208066039-0a7efd1c-8e40-455e-8894-940f8be47bbd.png)

## Nodejs

May be required for building the server on your local computer.

[Nodejs documentation](https://nodejs.org/en/docs/)

For Windows scoop users, simply input the following in powershell:

```powershell
scoop install nodejs
```

For MacOS homebrew users, simply input the following into the macOS terminal:

```macos
brew install node
```

## Confirm all packages are successfully installed

Use the `list` function for both package managers to identify all the software you have currently installed.

For Windows scoop users, simply input the following in powershell:

```powershell
scoop list
```

![Screenshot of scoop list](https://user-images.githubusercontent.com/75234613/208066093-e9ba998e-e549-4c1a-a542-9b335bf67511.png)

For MacOS homebrew users, simply input the following into the macOS terminal:

```macos
brew list
```

## Code Editors

This refers to software that allow you to edit code, usually with syntax highlighting.

I (Han Sheng) personally use [Visual Studio Code](https://code.visualstudio.com/).

Other options include:

- [Notepad++](https://notepad-plus-plus.org/downloads/)

### Git Graphical User Interface (GUI)

As our repositiory is hosted on GitHub, [GitHub Desktop](https://desktop.github.com/) would be less troublesome to set up.

Other GUIs such as [Sourcetree](https://www.sourcetreeapp.com/) may require additional user accounts to be created.

# Forking the Repository

## What is Forking?

From the [GitHub Docs](https://docs.github.com/en/get-started/quickstart/fork-a-repo#about-forks):

> A fork is a new repository that shares code and visibility settings with the original “upstream” repository.

Essentially, a fork is your copy of the entire repository. This allows multiple people to develop independently and simultaneously as everyone has their own copy. With this, you can experiment with and make edits to your own copy without affecting our "live" webpage and the main codebase.

The belowmentioned steps will guide you in forking our website's repository to your GitHub account.

> ❗ You should have created and logged in to your GitHub account at this stage.

## Steps to Fork the Website Repository

1. Navigate to our website's repository and click on the `Fork` button in the top right.

![Highlighted fork button](https://user-images.githubusercontent.com/75234613/208066017-1b43fa16-cc4f-4f35-8edb-6d3fc3eb02d4.png)

2. Click on the green `Create fork` button on this window.

![Creating a fork](https://user-images.githubusercontent.com/75234613/208066024-8c058af2-c097-414e-80b4-324b570208f1.png)

3. You should now see your forked copy of the repository at `your-username/PsyConnect.github.io` forked from `PsyConnect/PsyConnect.github.io`.

![Forked repository](https://user-images.githubusercontent.com/75234613/208066029-9046ec6f-11ee-4449-81a5-48d5dcafbdb8.png)

Congratulations! You now have your own online copy of the repository. But what if you (1) want to edit your code offline, (2) don't have an internet connection or (3) want to make multiple changes to different files?

# Cloning the Fork to Local Computer

GitHub's online code editor while useful has its limitations, therefore we need to obtain an offline copy of the repository for us to work on it with our installed code editors. However, this is not just a simple downloading of all files, we also want our local copy on our computers to be synchronised with our fork on GitHub. We can achieve this with cloning!

Feel free to refer to the [GitHub Docs](https://docs.github.com/en/get-started/quickstart/fork-a-repo#cloning-your-forked-repository) for more information on cloning.

## Steps to Clone the Fork

1. Open up GitHub Desktop and log in to your account. You may wish to refer to `2:48` in the [first video we mentioned](https://youtu.be/8Dd7KRpKeaE?t=168) to guide you through set up.
2. Go to `File` and click `Clone repository`.

![Screenshot of clone repository](https://user-images.githubusercontent.com/75234613/208065976-1a90ccff-7198-4f62-bd25-cd2a14692808.png)

3. Choose the forked repository `your-username/PsyConnect.github.io` and choose where you wish to save it in your computer under `Local path`.

![Screenshot of choosing repository to clone](https://user-images.githubusercontent.com/75234613/208065981-37aed904-ac93-4f98-83bb-71954c834de6.png)

# Our Workflow

How you will eventually make a change on our website follows the [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow#following-github-flow). The steps will be elaborated in [Making-Edits](Making-Edits.md) but the gist is as follows:

1. Create a branch of your fork
2. Make your changes locally
3. Commit your changes locally
4. Push your local commits to your remote fork
5. Submit a pull request in the upstream "live" repository
6. Address any issues during review
7. Merge your pull request
8. Delete your branch