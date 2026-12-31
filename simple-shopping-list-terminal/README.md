# Shopping list in the terminal

**What it does.** Keeps a shopping list in a text file called `shopping.txt`, which the script creates the first time you add an item.

## How to run it

Install Blood 0.0.28 and Clang first. [Start here on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-simple-shopping-list-terminal-start). Open a terminal in this folder, then run:

```sh
blood run -- add brown rice
blood run -- add milk
blood run                 # show the list
blood run -- bought 1     # mark item 1 as bought
blood run -- clear        # asks for confirmation
blood run -- clear yes    # empties the whole list
```

To check the script's tests, run `blood test`.

## Try a change

Clearing the list removes everything, including items you have not bought yet. There is no undo.

Read the full free guide: [Shopping list in the terminal](https://drunk-kraken.github.io/blood-harbor/guides/simple-shopping-list-terminal/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=everyday-scripts-for-beginners-simple-shopping-list-terminal).

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.28. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
