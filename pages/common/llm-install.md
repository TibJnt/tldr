# llm install

> Install Python packages into the same environment as LLM.
> See also: `llm uninstall`, `llm plugins`.
> More information: <https://llm.datasette.io/en/stable/plugins/installing-plugins.html>.

- Install one or more packages from PyPI:

`llm install {{package1 package2 ...}}`

- Upgrade an installed package to the latest version:

`llm install {{[-U|--upgrade]}} {{package}}`

- Install a local project in editable mode:

`llm install {{[-e|--editable]}} {{path/to/project}}`

- Reinstall a package without using the download cache:

`llm install --force-reinstall --no-cache-dir {{package}}`

- Include pre-release and development versions when installing a package:

`llm install --pre {{package}}`
