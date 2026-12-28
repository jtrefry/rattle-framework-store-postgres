<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-store-postgres: Keep your data in PostgreSQL. Your code stays the same. The picture is of Glowcap, a green rattlesnake among glowing mushrooms.">
</p>

<h1 align="center">rattle-framework-store-postgres</h1>

<p align="center">
  <b>Keeps the data of your <a href="https://github.com/anthropics/rattle">Rattle</a> app in PostgreSQL, so that several servers can share it.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-store-postgres/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-store-postgres/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

Records are rows in one PostgreSQL table. Your app reads and writes them through [rattle-framework-store](https://github.com/jtrefry/rattle-framework-store), and this library turns each change into one database transaction.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

Use it if your app runs on more than one server, or if you already have a PostgreSQL database. All the servers can then share the same data safely.

It is a separate library so that apps that keep their data in files do not include a PostgreSQL client. Your code looks the same in both cases, so you can start with files and switch later.

## An example

This program counts how many times it has run.

```rust
#![dialect(Rust)]
#![never_panics]

use std::io;
use std::process::ExitCode;

use postgres::Config;
use store::{Folder, Store};
use store_postgres::Postgres;

fn run() -> io::Result<i64> {
    let store = Store::new(Postgres::connect(Config::from_env()?)?);
    let runs = Folder::root().folder("counts")?.key("runs")?;
    store.change(|change| {
        let next = change.get::<i64>(&runs)?.unwrap_or(0).saturating_add(1);
        change.put(&runs, &next)?;
        Ok(next)
    })
}

fn main() -> ExitCode {
    match run() {
        Ok(count) => {
            base::print(&format!("run {count}\n"));
            ExitCode::SUCCESS
        }
        Err(error) => {
            base::log(&format!("{error}"));
            ExitCode::FAILURE
        }
    }
}
```

`Config::from_env()` reads the usual PostgreSQL settings from the environment: `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD` and `PGDATABASE`. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `Postgres::connect(config)` | Connects, and keeps records in a table named `records`. It creates the table if needed, and opens up to 8 connections |
| `Postgres::open(config, table, most)` | The same, with your own table name and your own limit on connections |

Your database also has a limit on connections. Make sure that all your servers together stay below it.

If you want your own tables and your own SQL, use [rattle-framework-postgres](https://github.com/jtrefry/rattle-framework-postgres) directly. Both can use the same database.

## What happens when things go wrong

- **Two servers change the same record at once:** they take turns. Servers that work on other records do not have to wait.
- **The connection breaks during a save:** you get an error. The library does not send the save again, because the database may already have received it, and then it would be saved twice.
- **A record is longer than 8 MiB as JSON:** you get an error, and nothing is saved. The library could not read such a record again.
- **The database restarts:** the library notices that its connections are closed and opens new ones.

We test this by cutting the connections of a busy program many times a second. No saved data was lost, saved twice or half saved.

## How do I add this library to my app?

You can add this library with the framework script, or you can add it by hand. The script is the usual path for an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) created. The hand path is for an app that you set up yourself.

### How do I add it with the script?

The script already knows which libraries belong together. Run this in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add store-postgres
```

The script also adds any other libraries that this one needs.

### How do I add it by hand?

Clone this library next to the other libraries your app uses. This library's module is `rattle_framework_store_postgres`. Add this to `MODULE.bazel`, and add `@rattle_framework_store_postgres//:store_postgres` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_store_postgres")
local_path_override(
    module_name = "rattle_framework_store_postgres",
    path = "../rattle-framework-store-postgres",
)
```

Add entries for `rattle-framework-base`, `rattle-framework-crypto`, `rattle-framework-json`, `rattle-framework-postgres` and `rattle-framework-store` in the same way. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for cloning a library and for the unofficial community registry.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game keeps its records in files. This library is for apps that need a database. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that records are only ever kept in a table whose name has at most 40 lowercase letters, digits and `_`, and does not start with a digit. So nothing in the name can end it in SQL. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Glowcap. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
