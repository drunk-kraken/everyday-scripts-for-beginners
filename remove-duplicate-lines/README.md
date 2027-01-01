# Remove duplicate lines from a text file

**What it does.** Removes repeated items from a plain text list with one item per line. By default it reads the included `list.txt` and writes `list.txt.unique.txt`. It keeps the first copy of each item and the original order, trims spaces around each item, and skips blank lines. The original file stays unchanged.

## How to run it

Install Blood 0.0.28 and Clang first. [Start here on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-remove-duplicate-lines-start). Open a terminal in this folder, then run:

```sh
blood run
```

The script stops without writing anything if the output file already exists.

To check the script's tests, run `blood test`.

## Try a change

Move or delete `list.txt.unique.txt`, then ignore the difference between capital and lowercase English letters:

```sh
blood run -- list.txt ignore-case
```

Read the full free guide: [Remove duplicate lines from a text file](https://drunk-kraken.github.io/blood-harbor/guides/remove-duplicate-lines/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-remove-duplicate-lines).

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.28. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
