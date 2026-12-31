# Split a big text file

**What it does.** Splits a plain text file into smaller files by number of lines. By default it reads the included `notes.txt` and writes four lines to each new file. The original file stays unchanged.

## How to run it

Install Blood 0.0.28 and Clang first. [Start here on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-split-a-text-file-start). Open a terminal in this folder, then run:

```sh
blood run
```

This creates `notes.txt.part-1.txt`, `notes.txt.part-2.txt` and `notes.txt.part-3.txt`. The script stops without writing anything if one of the files it wants to create already exists.

To check the script's tests, run `blood test`.

## Try a change

Move or delete the generated parts, then choose another file and the number of lines per part:

```sh
blood run -- notes.txt 100
```

Read the full free guide: [Split a big text file](https://drunk-kraken.github.io/blood-harbor/guides/split-a-text-file/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-split-a-text-file).

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.28. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
