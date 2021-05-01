# Flashcards

Tag any notes that you'd like to put flashcards in as `#flashcards` (This can be configured in the settings). 

## Single-line (Remnote style)

The prompt and the answer are separated by `::`.

```markdown
the question goes on this side::answer goes here!
```

## Multi-line

The front and the back of the card are separated by `?`.

```markdown
Front of multiline
?
Backside of multiline card
```

These can also span over multiple lines as long as both sides "touch" the `?`:

```
As per the definition
of "multiline" the prompt
can be on multiple lines
?
same goes for
the answer
```

Note that multi-line flashcards should have a blank line after them.

## Cloze cards

You can easily add cloze deletion cards using `==highlights==`. Anything that is `==highlighted==` will be a cloze deletion.

### Example

```markdown
We hold these truths to be self-evident, that all men are created equal,
that they are endowed by their Creator with certain unalienable Rights,
that among these are ==Life==, ==Liberty== and ==the pursuit of Happiness==.
```

The text above produces the following flashcard:

<img src="https://raw.githubusercontent.com/st3v3nmw/obsidian-spaced-repetition/master/assets/cloze_sample.png" />

## Reviewing

Once done creating cards, click on the crosshairs button on the left ribbon to start reviewing the flashcards. After a card is reviewed, a HTML comment is added containing the next review day, the interval, and the card's ease.

```
<!--SR:Thu Apr 22 2021,3,250-->
```

Wrapping in a HTML comment makes the scheduling information not visible in the notes preview. For single-line cards, you can choose whether you want the HTML comment on the same line or on a separate line in the settings. Putting them on the same line prevents breaking of list structures in the preview or after auto-formatting.

Note that you can skip a card by simply pressing `S` (case doesn't matter).

### Faster Review

To review faster, use the following keyboard shortcuts:
- `Space/Enter` => Show answer
- `1` => Review as `Hard`
- `2` => Review as `Good`
- `3` => Review as `Easy`

## Context

If the parent note has heading(s), the flashcard will have a title containing the context.

Taking the following note:

```markdown
#flashcards

# Trivia

## Capitals

### Africa

Kenya::Nairobi

### North America

Canada::Ottawa
```

The flashcard for `Kenya::Nairobi` will have `Trivia > Capitals > Africa` as the context/title whereas the flashcard for `Canada::Ottawa` will have `Trivia > Capitals > North America` as the context/title.

## Open parent file

The `Open file` link in the review modal allows you to open the file that contains the flashcard being reviewed.

## Deleting cards

To delete a card, simply delete the scheduling information & the card text.
