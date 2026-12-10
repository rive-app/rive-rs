> [!WARNING]
> Rive no longer supports or maintains this runtime. It gets no fixes or support, and there is no guarantee it can read files made with current versions of the Rive editor. Rive does not review issues or pull requests. The repository stays public for reference.
>
> For a supported runtime, see [Rive's runtimes](https://rive.app/docs/runtimes/getting-started).

![CI](https://github.com/rive-app/rive-rs/actions/workflows/ci.yml/badge.svg)
![Discord badge](https://img.shields.io/discord/532365473602600965)
![Twitter handle](https://img.shields.io/twitter/follow/rive_app.svg?style=social&label=Follow)

# rive-rs

![Rive hero image](https://cdn.rive.app/rive_logo_dark_bg.png)

A Rust runtime library for [Rive](https://rive.app).

> [!NOTE]  
> This runtime uses [Vello](https://github.com/linebender/vello) as a render back-end, which has certain limitations. Refer to [Known Issues](#known-issues) for details.

## Table of contents

- ⭐️ [Rive Overview](#rive-overview)
- 🚀 [Getting Started](#getting-started)
- ❓ [Known issues](#known-issues)

## Rive overview

[Rive](https://rive.app) is a real-time interactive design and animation tool that helps teams
create and run interactive animations anywhere. Designers and developers use our collaborative
editor to create motion graphics that respond to different states and user inputs. Our lightweight
open-source runtime libraries allow them to load their animations into apps, games, and websites.

🏡 [Homepage](https://rive.app/)

📘 [Rive Documentation](https://rive.app/community/doc)

🛠 [Rive Forums](https://rive.app/community/forums/home)

## Getting started

You will need a Rust toolchain and a C compiler to build. You can can install
the Rust toolchain using [rustup].

### Get submodules

To be able to compile the repo, you need to also clone/update the submodules:

```bash
$ git submodule update --init
```
...or, when cloning:

```bash
$ git clone --recurse-submodules https://github.com/rive-app/rive-rs.git
```

### Running the viewer

To open the included viewer, run:

```bash
$ cargo run --release
```

Then, drop any `.riv` file into the window to open it. Scroll to control the size of
the grid of copies.

[rustup]: https://rustup.rs

### Awesome Rive

For even more examples and resources on using Rive at runtime or in other tools, checkout the [awesome-rive](https://github.com/rive-app/awesome-rive) repo.

See the [rive-bevy repository](https://github.com/rive-app/rive-bevy) that makes use of this runtime.

## Known issues

The [Vello](https://github.com/linebender/vello) render back-end may lead to some inconsistencies in comparison to the original design:

- Image meshes: They can exhibit small inconsistencies at triangle borders, there can be gaps between triangles, transparent meshes will overdraw at triangle borders.
- Very high number of clips: The pinned Vello revision renders very high numbers of clips incorrectly.
- All strokes will have round joins and caps.

