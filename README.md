# anki-cards

A few files I use to make my English-Japanese-Taiwanese Mandarin Anki flashcards.

Provide input by adding to `input.tsv`. The instructions in `AGENTS.md` tell the LLM how to take that file and generate an output file that'll be left in a directory called `/output`. That should be enough to paste in to Anki, assuming you've already added a plugin that allows for importing from the clipboard.

I recommend running this command to avoid dirtying Git's status:

```shell
git update-index --skip-worktree input.tsv
```

`.vscode/settings.json` contains some useful settings that'll ensure your tab key will ensure correct text formatting.

`.vscode/extensions.json` will recommend the Rainbow CSV extension if it's not already installed. That one makes editing `input.tsv` from within VS Code much simpler, so I strongly recommend it.

`.gitattributes` has a few lines that ensure Linux style line endings are always used, even in the extremely unfortunate case that this repo is every accessed on a Windows machine.
