# ghūl repository template

[![CI/CD](https://img.shields.io/github/actions/workflow/status/ghul-lang/ghul-repository-template/cicd.yml?branch=main)](https://github.com/ghul-lang/ghul-repository-template/actions?query=workflow%3ACICD)
[![Release](https://img.shields.io/github/v/release/ghul-lang/ghul-repository-template?label=release)](https://github.com/ghul-lang/ghul-repository-template/releases)
[![Release Date](https://img.shields.io/github/release-date/ghul-lang/ghul-repository-template)](https://github.com/ghul-lang/ghul-repository-template/releases) 
[![Issues](https://img.shields.io/github/issues-search/ghul-lang/ghul?query=is%3Aopen%20is%3Aissue%20label%3Aghul-repository-template&label=issues)](https://github.com/ghul-lang/ghul/issues?q=is%3Aopen+is%3Aissue+label%3Aghul-repository-template) 
[![License](https://img.shields.io/github/license/ghul-lang/ghul-repository-template)](https://github.com/ghul-lang/ghul-repository-template/blob/main/LICENSE)
[![ghūl](https://img.shields.io/badge/gh%C5%ABl-100%25!-information)](https://ghul.dev)

This is a GitHub template repository for starting a [ghūl](https://ghul.dev) project. It has:

- a small program that the compiler builds to a native Linux executable, and a test for it
- a dev container, so you can edit, build and test the project without installing ghūl on your machine
- build, test and run tasks for Visual Studio Code
- a GitHub Actions workflow that tests and builds the program, and makes a release of it

You don't need the .NET SDK. If you want to build for .NET, see [building for .NET](#building-for-net).

## Creating your project

Click [Use this template](https://github.com/ghul-lang/ghul-repository-template/generate), then change the name:

- in `ghul-project.json`, change `example-project` to the name of your program
- in `.github/workflows/cicd.yml`, change `example-project` to the same name
- in `.github/CODEOWNERS`, change `your-github-username` to your GitHub username
- in `VERSION`, set the lowest version number you want for the first release
- delete `.github/workflows/review.yml`, which only reviews changes to this template

## Opening your project

You can open your project in a container or on your own machine:

- **In a [GitHub Codespace](https://github.com/features/codespaces):** click **Code**, then **Codespaces**.
- **In a container on your machine:** install Docker, [Visual Studio Code](https://code.visualstudio.com/) and its [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension. Open the folder, then choose **Reopen in Container**.
- **Without a container:** install Visual Studio Code and the [ghūl extension](https://marketplace.visualstudio.com/items?itemName=degory.ghul). The extension offers to install the `ghul` command-line tool. You can also [install it yourself](https://github.com/ghul-lang/ghul-cli#installing).

In the containers, the extension installs `ghul` when you open the project. Open a new terminal after that to use `ghul` there.

## Building, running and testing

```sh
ghul build      # writes the program to out/native
ghul run        # builds the program and runs it
ghul test       # builds the tests and runs them
```

In Visual Studio Code, press `Ctrl+Shift+B` to build. To test or run, choose **Tasks: Run Task** from the command palette.

The source files are in `src` and the tests are in `tests`. The compiler reads every `.ghul` file in them. A test is a function marked with `@test()`.

To use a library, run `ghul add <name> <git-url>`, or add it to `dependencies` in `ghul-project.json`. The [ghul-cli documentation](https://github.com/ghul-lang/ghul-cli/blob/main/docs/projects.md) describes everything you can put in that file.

## The workflow

GitHub runs `.github/workflows/cicd.yml` for each pull request and each push to `main`. It runs the tests, builds the program for Linux x64, and checks that the built program runs. For a push to `main`, it also makes a GitHub release that contains the program.

## Building for .NET

To build for .NET as well as Linux:

1. In `ghul-project.json`, change `targets` to `["native", "dotnet"]`.
2. In `.devcontainer/devcontainer.json`, change `image` to `mcr.microsoft.com/dotnet/sdk:10.0`. Without a container, install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).
3. Build with `ghul build --target dotnet`, or build and run with `ghul run --target dotnet`. Run the tests with `ghul test` as before: they run as a native program, because the ghūl test library doesn't support .NET.

If you want an MSBuild project, for example to make a NuGet package, use the [ghūl .NET templates](https://github.com/ghul-lang/ghul-templates) instead.

## Issues

[View open issues](https://github.com/ghul-lang/ghul/issues?q=is%3Aopen+is%3Aissue+label%3Aghul-repository-template) or [raise a new one](https://github.com/ghul-lang/ghul/issues/new?labels=ghul-repository-template).
