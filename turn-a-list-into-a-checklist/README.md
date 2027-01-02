# Turn a plain text list into a checklist

**What it does.** Turns a plain text list into a Markdown checklist. By default it reads the included `list.txt` and writes `list.txt.checklist.md`, with `- [ ] ` in front of each item. It trims spaces around each item and skips blank lines. The original file stays unchanged. Every item aboard gets its own box.

## How to run it

Install Blood 0.0.30 and Clang first. [Start here on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-turn-a-list-into-a-checklist-start). Open a terminal in this folder, then run:

```sh
blood run
```

The script stops without writing anything if the output file already exists.

To check the script's tests, run `blood test`.

## Try a change

Number the items instead of making a checklist:

```sh
blood run -- list.txt numbered
```

This writes a separate `list.txt.numbered.txt` file.

Read the full free guide: [Turn a plain text list into a checklist](https://drunk-kraken.github.io/blood-harbor/guides/turn-a-list-into-a-checklist/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-turn-a-list-into-a-checklist).

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.30. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
