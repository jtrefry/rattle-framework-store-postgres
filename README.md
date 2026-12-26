<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-store-postgres: Records in PostgreSQL. The same code as with files. The picture is of Glowcap, a green rattlesnake among glowing mushrooms.">
</p>

<h1 align="center">rattle-store-postgres</h1>

<p align="center">
  <b>Records in PostgreSQL for <a href="https://github.com/anthropics/rattle">Rattle</a>, through the same store as records in files.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

For an app that runs on several machines, or already has a database. The app uses it through [rattle-store](https://github.com/jtrefry/rattle-store), so moving from files changes one line.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use std::io;

use json::{FromJson, ToJson};
use postgres::Config;
use store::{Folder, Store};
use store_postgres::Postgres;

#[derive(FromJson, ToJson)]
pub struct Note {
    text: String,
}

pub fn first_note(config: Config) -> io::Result<Option<Note>> {
    let store = Store::new(Postgres::connect(config)?);
    let key = Folder::root().folder("notes")?.key("first")?;
    store.change(|change| change.put(&key, &Note { text: "hello".to_string() }))?;
    store.get(&key)
}
```

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `Postgres::connect(config)` | The records in one table of your database |
| Several records at once | One transaction. Two apps that change the same records take turns |
| A connection that breaks | A save is never sent twice when it may have worked the first time |

For your own tables and your own SQL, use [rattle-postgres](https://github.com/jtrefry/rattle-postgres) directly.

## Until it is here

[rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) keeps records in PostgreSQL today, when `PGHOST` is set.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game keeps its records in files. This library is for apps that need a database. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on `rattle-store`, `rattle-postgres`, `rattle-base`. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

The snake at the top is Glowcap. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
