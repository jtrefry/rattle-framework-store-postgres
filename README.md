<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-store-postgres: Records in PostgreSQL. The same code as with files. The picture is of Glowcap, a green rattlesnake among glowing mushrooms.">
</p>

<h1 align="center">rattle-store-postgres</h1>

<p align="center">
  <b>Records in PostgreSQL for <a href="https://github.com/anthropics/rattle">Rattle</a>, through the same store as records in files.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-store-postgres/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-store-postgres/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-a-save-does">What a save does</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

For an app that runs on several machines, or already has a database. The app uses it through [rattle-store](https://github.com/jtrefry/rattle-store), so moving from files changes one line.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::env;
use std::io;
use std::process::ExitCode;
use std::time::Duration;

use postgres::Config;
use store::{Folder, Store};
use store_postgres::Postgres;

fn setting(name: &str) -> io::Result<String> {
    env::var(name).map_err(|_| io::Error::new(io::ErrorKind::InvalidInput, format!("set {name}")))
}

fn run() -> io::Result<i64> {
    let store = Store::new(Postgres::connect(Config {
        host: setting("PGHOST")?,
        port: 5432,
        user: setting("PGUSER")?,
        password: setting("PGPASSWORD")?,
        database: setting("PGDATABASE")?,
        timeout: Duration::from_secs(5),
        // Only for a database on this computer or on a private network: there
        // is no TLS, and these would show the password on the way.
        allow_cleartext: false,
        allow_md5: false,
    })?);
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

CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `Postgres::connect(config)` | Your records in the table `records`, which it makes if needed. It opens up to 8 connections, when they are needed |
| `Postgres::open(config, table, most)` | The same with your own table and limit. All your programs together must stay below the database's own limit |

What you do with the records is in [rattle-store](https://github.com/jtrefry/rattle-store). `Config` is from [rattle-postgres](https://github.com/jtrefry/rattle-postgres). For your own tables and your own SQL, use that library directly, in the same database if you like.

## What a save does

- **It is one transaction.** Several servers can use the same database: those that change the same records take turns, and others do not wait.
- **It is never sent twice.** When a connection breaks before the answer comes, the save may have worked. So you get an error, and not a second save.
- **A connection that broke while nobody used it is replaced**, so the app goes on after the database restarts.

The tests cut the connections of a busy program every few milliseconds. No answered save is lost, none is saved twice, and none is there by half.

## Use it in your app

Add this to `MODULE.bazel`, and `@rattle_store_postgres//:store_postgres` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_store_postgres")
local_path_override(
    module_name = "rattle_store_postgres",
    path = "../rattle-store-postgres",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-crypto`, `rattle-json`, `rattle-postgres` and `rattle-store` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game keeps its records in files. This library is for apps that need a database. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **There is no TLS.** The password is safe on the way, but the records are not. Keep the database on the same computer or on a private network.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on [rattle-store](https://github.com/jtrefry/rattle-store), [rattle-postgres](https://github.com/jtrefry/rattle-postgres) and [rattle-base](https://github.com/jtrefry/rattle-base). [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Glowcap. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
