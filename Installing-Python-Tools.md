# Overview

This guide will install the tools used to run the `Python` programming language using an application called `uv`. The following instructions are a paraphrase of [https://docs.astral.sh/uv/guides/install-python/](https://docs.astral.sh/uv/guides/install-python/).

## Installing `uv`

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