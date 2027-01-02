# Everyday scripts for beginners

Free beginner script templates to automate boring tasks: rename a whole folder of photos, sort downloads, count words, add up expenses, keep a shopping list, pick dinner, split a big text file, and remove duplicate lines. Hoist the sails and let a small script do the chores.

Written in [Blood](https://github.com/anomalyco/blood), a new programming language. **Unofficial, by The Drunk Kraken.** You don't need to know much programming to run them. Every script here was checked with Blood 0.0.30 on Linux.

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.30. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

**New here? [Start on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-intro)** with a plain-English introduction.

## Choose a task

| Template | Step-by-step guide |
|---|---|
| [Your first Blood script](hello/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/your-first-blood-script/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-hello) |
| [Batch rename photos](batch-rename-photos/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/batch-rename-photos/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-batch-rename-photos) |
| [Count words in a text file](count-words-in-a-text-file/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/count-words-in-a-text-file/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-count-words-in-a-text-file) |
| [Random dinner generator](random-dinner-generator/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/random-dinner-generator/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-random-dinner-generator) |
| [Sum a CSV by category](sum-by-category-csv/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/sum-by-category-csv/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-sum-by-category-csv) |
| [Shopping list in the terminal](simple-shopping-list-terminal/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/simple-shopping-list-terminal/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-simple-shopping-list-terminal) |
| [Organize downloads by file type](organize-downloads/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/automate-a-boring-task-with-blood/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-organize-downloads) |
| [Split a big text file](split-a-text-file/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/split-a-text-file/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-split-a-text-file) |
| [Remove duplicate lines from a text file](remove-duplicate-lines/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/remove-duplicate-lines/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-remove-duplicate-lines) |
| [Turn a plain text list into a checklist](turn-a-list-into-a-checklist/) | [Free guide](https://drunk-kraken.github.io/blood-harbor/guides/turn-a-list-into-a-checklist/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-table-turn-a-list-into-a-checklist) |

## Quick start

1. Follow the [installation guide](https://drunk-kraken.github.io/blood-harbor/guides/install-blood/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-install) to install Blood and Clang. On Windows, use WSL (Windows Subsystem for Linux). If a newer version of Blood complains, run `blood toolchain install 0.0.30`.
2. Click **Use this template** to make your own copy, or download this repository and unzip it.
3. Open a terminal inside the folder you want. For the first script:

```sh
cd hello
blood run -- Sam
```

4. Open `main.blood` in a text editor, change one small thing, save, and run it again.
5. Run `blood test` in the same folder to run that script's tests.

Renaming photos and organizing downloads only show a preview until you run `blood run -- go`. Try them on copies of your files first.

## Get more help

- [All beginner guides on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/guides/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-guides)
- [More free downloads](https://drunk-kraken.github.io/blood-harbor/free/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-free)
- [Blood error decoder](https://drunk-kraken.github.io/blood-harbor/tools/blood-error-decoder/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-errors)
- Prefer to ask an AI? Try the [free AI prompts for small scripts](https://github.com/drunk-kraken/ai-prompts-for-small-scripts).

## Make it your own

Copy any folder and edit it for a task you repeat. Keep `main.blood` and `package.blood` together. If your own scripts save personal files, don't commit those files to a public repository.

## License

The free material in this repository is available under the [MIT License](LICENSE).

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
