# Set up hire-your-consultant as a Claude Project

This bundle recreates the Hire your consultant workflow in a Claude Project. You don't need to install a plugin or a skill. If your organization's rules allow it, the preferred route is to ask an Owner of your Claude Enterprise organization to provision the original skill for the whole organization. Check with your admin before using this bundle if skills are disabled for compliance reasons.

## What's in this bundle

- `01-project-instructions.md`: text to paste into the project instructions.
- `02-knowledge/`: reference guides, example decks and the JSON schema to upload to the project.
- `03-hire-your-consultant-scripts.zip`: the checker and renderer. In the GitHub repository this is a plain folder, so zip it first. Keep this as a zip; attach it to a chat or unzip it on your computer.
- `04-prompt-templates.md`: opening messages you can copy into a chat.
- `LICENSE`: the original MIT license.

## Set up the project

1. Unzip `hire-your-consultant-claude-project.zip` on your computer.
2. In Claude, open **Projects** and click **+ New Project**. Give it a name, such as "Consulting decks". If asked to choose visibility, start by keeping it private. If you see **Project coordinator**, turn it off to create a classic project, which can be shared.
3. Click **Set project instructions**, paste the entire contents of `01-project-instructions.md`, and click **Save instructions**.
4. In the project's knowledge area on the right, click **+** and upload the individual files inside `02-knowledge/`, keeping their original file names. Upload the files themselves, not the folder.
5. Optionally share the project. If your admin allows sharing, click the share button next to the project name and add colleagues, or set General access to **Everyone at [your organization]**. Give colleagues view access unless they need to edit the project. Send them `03-hire-your-consultant-scripts.zip` and `04-prompt-templates.md` as well, since those files are not part of project knowledge.

If Claude doesn't let you upload a file, add its contents with the project's option for adding text content, and name that item exactly as the original file. If you only need to save space, the largest files are optional: `cobalt-ledger-deep.json` (about 225 KB) and `storyline.schema.json` (about 116 KB). The two smaller examples and `spec-guide.md` cover most specs.

## Use it with code execution

Code execution and file creation must be enabled for your account; in Claude Enterprise, an admin may control this setting.

1. Start a new chat inside the project.
2. Copy an opener from `04-prompt-templates.md`. Attach your source material and `03-hire-your-consultant-scripts.zip`. If the first message already has many attachments, you can attach the scripts later, before Claude builds the deck.
3. Answer Claude's multiple-choice checkpoints. Claude will check the deck and return an editable `.pptx` and a `-sources.xlsx` workbook.

Scripts attached to one chat don't necessarily carry over to another, so attach the scripts zip again in each new chat.

## Use it without code execution

Start the chat the same way, but attach only your source material and add: "Code execution is unavailable. Give me the final spec.json so I can render it on my computer." Claude will review the spec itself and return the JSON for you to render locally.

## Render on your own computer

1. Install Python 3 if you don't already have it. Check that you're allowed to install it on your work laptop.
2. Unzip `03-hire-your-consultant-scripts.zip`. You'll get a `scripts` folder.
3. Copy Claude's JSON, without the surrounding code fences, and save it as `spec.json` in the same folder that contains `scripts`.
4. Open a terminal in that folder and install the dependencies once:

```text
pip install python-pptx openpyxl jsonschema pillow
```

5. Check and render the deck:

```text
python scripts/check.py spec.json
python scripts/render.py spec.json --out out
```

The `out` folder will contain `spec.pptx` and `spec-sources.xlsx`. To change the look, add a theme to the render command, for example `--theme forest`. On some computers the commands are `python3` and `pip3`, or `py` and `py -m pip` on Windows. If checker errors or rendering warnings appear, paste them back to Claude in the same chat to get a corrected spec.

The optional `verify.py` script re-opens web sources and needs internet access. Install `pymupdf` as well if you want it to read PDF sources.