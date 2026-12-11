# ghost-check

Type in your username, find every public account that still has it across 400+ sites, and delete what you don't need. Built on [Sherlock](https://github.com/sherlock-project/sherlock), a free open-source tool.

## Add it to Claude

1. Download **`ghost-check.zip`** from this repo.
2. In Claude, open **Customize → Skills**, click **+ → Create skill → Upload a skill**, and pick the zip. (Code execution needs to be on in Settings → Capabilities.)
3. Ask: "Run a ghost check on my username: ____"

## Or run Sherlock yourself

```bash
pip install sherlock-project
sherlock YOUR_USERNAME --print-found
```

## Ground rules

Only for your own usernames. It's a self-audit, not a way to look up other people.

Made by [@anshgotenks](https://instagram.com/anshgotenks).
