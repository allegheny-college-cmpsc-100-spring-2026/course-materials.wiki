# Overview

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
powershell -c "irm https://astral.sh/uv/install.ps1 | more"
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