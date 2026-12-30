# Timelink home template

> [!TIP]
> Part of **[Timelink](https://github.com/time-link/timelink-py)** — software for
> micro-historical research: transcribe historical sources in Kleio notation,
> link records, reconstitute biographies and infer networks of relations.
>
> | | |
> |---|---|
> | 📖 Documentation | <https://time-link.github.io/timelink-docs/> |
> | 🐍 Python package, CLI & web app | [time-link/timelink-py](https://github.com/time-link/timelink-py) |
> | ⚙️ Kleio translator server | [time-link/timelink-kleio](https://github.com/time-link/timelink-kleio) |
> | 🧩 VS Code extension | [time-link/timelink-vscode](https://github.com/time-link/timelink-vscode) |
> | 🏗 Single-project template | [timelink-project-template](https://github.com/time-link/timelink-project-template) |

This repository is a template for a **Timelink home**: a directory holding one or
more [Timelink projects](https://github.com/time-link/timelink-project-template),
each with its own source files in Kleio notation and database.

## Layout

```
├── .timelink-home    marker file: identifies this directory as a Timelink home
├── database          databases of the home
├── projects          the Timelink projects of this home
└── system            configuration and support files
```

## Usage

Use this repository as the starting point for a Timelink installation with
multiple projects: create each project from the
[timelink-project-template](https://github.com/time-link/timelink-project-template)
inside `projects/`. The Timelink web app and the Kleio server serve the home
directory and its projects in multi-project mode.

Documentation: <https://time-link.github.io/timelink-docs/>
