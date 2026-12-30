# Prompt templates

Open a new chat in your Claude Project and paste one of these. Replace the bracketed text, or keep the example wording, and attach your source files to the same message.

If code execution is available, also attach `03-hire-your-consultant-scripts.zip` to the chat. You can attach it with your first message or at any later checkpoint.

## Full deck (`deck_detailed`)

```text
Mode: deck_detailed. Create a deck from the attached files on why our churn doubled this year, for the board.
```

Public data alternative:

```text
Mode: deck_detailed. Create a deck: our CEO has to decide whether to launch an AI package for our small-business customers. Build it from public data.
```

## Deep deck (`deck_deep`)

```text
Mode: deck_deep. Create a deep deck, 30–40 slides: should we enter mid-market AP automation by Q3 2027? Work it through as a problem from public data.
```

## Storyline only (`deck_flow`)

```text
Mode: deck_flow. Create a ghost deck: should we enter the Texas home-care market? Storyline only, no data yet.
```

## Single slide (`single_slide`)

Attach your cost breakdown file, such as `cost-breakdown.xlsx`:

```text
Mode: single_slide. Create one slide: our three biggest cost levers, from the attached cost breakdown.
```

## Compile or restyle a finished analysis

Attach your finished memo or draft deck:

```text
Mode: compile. Compile the attached analysis into a deck for the board: keep its numbers and conclusions. Variant: restyle.
```

Change `restyle` to `restructure` if Claude may reorder, split or merge slides while keeping the content and conclusion.

## Optional endings

Add one line at the end when needed:

```text
Code execution is unavailable. Give me the final spec.json so I can render it on my computer.
```

```text
Turn the approved ghost deck into a full deck (deck_detailed), filling in the data from the attached files. Render it with the forest theme.
```

For the second one, continue in the same chat, or attach the earlier `spec.json`.
