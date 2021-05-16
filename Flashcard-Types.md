Tag any notes that you'd like to put flashcards in as `#flashcards` (This can be configured in the settings).\
As of v1.4.3, you can use different tags to create different card decks. 

## Single-line (Remnote style)

The prompt and the answer are separated by `::` (this can be configured in settings).

```markdown
the question goes on this side::answer goes here!
```

## Multi-line

The front and the back of the card are separated by `?` (this can be configured in settings).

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
