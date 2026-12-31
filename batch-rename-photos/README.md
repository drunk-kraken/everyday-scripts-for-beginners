# Batch rename photos

**What it does.** Gives every file in the `photos` folder a numbered name, such as `holiday-01.jpg`. It shows a preview first and renames only when you add `go`. Works on macOS and Linux, which include the `mv` command.

## How to run it

Install Blood 0.0.28 and Clang first. [Start here on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-batch-rename-photos-start). Open a terminal in this folder, then run:

```sh
blood run         # preview the new names
blood run -- go   # rename for real
```

To check the script's tests, run `blood test`.

## Try a change

Copy your photos before renaming. There is no undo list. To change the names, edit `let prefix = "holiday"` in `main.blood`.

Read the full free guide: [Batch rename photos](https://drunk-kraken.github.io/blood-harbor/guides/batch-rename-photos/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-batch-rename-photos).

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.28. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
