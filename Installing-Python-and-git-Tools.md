# Overview

## `git`

`git` is a program that we use to send our updates to Github. While `git` _is not_ Github, they are highly related.

## Installing `git`

If you are using Mac or Unix, it's likely `git` has already been installed. To check if you have a functioning install of git, open you terminal in VSCode and type:
```
git --version
```
If you see a message _similar to_ `git version 2.39.5`, you have `git` installed.

> [!WARNING]
> If you are using Windows, it's possible that `git` hasn't been installed yet.
> Install using the following installer:
> * https://github.com/git-for-windows/git/releases/tag/v2.52.0.windows.1

## Configuring `git`

Run the following commands individually in sequence with the relevant information filled in:
```bash
git config --global user.email "YOUR_ALLEGHENY_EMAIL"
```
```bash
git config --global user.name "YOUR_GITHUB_USERNAME"
```
```bash
git config --global core.editor "code --wait"
```

## Installing `uv`

This guide will install the tools used to run the `Python` programming language using an application called `uv`. The following instructions are a paraphrase of [`uv` installation documentation](https://docs.astral.sh/uv/guides/install-python/).

### Mac and Unix

Use `curl` to download and install the package manager:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

>[!NOTE]
> In the event of an error, you should also try:
> ```bash
> wget -qO- https://astral.sh/uv/install.sh | sh
> ```

### Windows

Use `Powershell` to install `uv`:
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## Installing `Python`

We'll use `uv` to install the latest version of Python:
```bash
uv python install
```

To verify your installation, run:
```bash
uv run python --version
```
If Python installed correctly, you should see a message _similar to_: `Python 3.12.12`.

### Installing `gatorgrader`

`gatorgrader` is our in-house grading tool: a program that allows both you and the instructional staff
to assess your progress on assignments in the course. To install it:
```bash
uv pip install gatorgrade
```
To use this tool in our assignments, run the following command in a given assignment folder:
```bash
uv run gatorgrade --config .gatorgrade.yml
```