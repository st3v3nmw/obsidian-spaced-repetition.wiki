Check [this](https://github.com/st3v3nmw/obsidian-spaced-repetition/wiki/Decks) for deck creation.

[Piotr Wozniak's 20 rules of knowledge formulation](https://supermemo.guru/wiki/20_rules_of_knowledge_formulation) is a great introduction on proper flashcard creation.

## Single-line Basic (Remnote style)

The prompt and the answer are separated by `::` (this can be configured in settings).

```markdown
the question goes on this side::answer goes here!
```

## Single-line Reversed

Creates two cards `side1:::side2` & the reversed version `side2:::side1`.

The prompt and the answer are separated by `:::` (this can be configured in settings).

```markdown
the question goes on this side:::answer goes here!
```

## Multi-line Basic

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

## Multi-line Reversed

Creates two cards `side1??side2` & the reversed version `side2??side1`.

The front and the back of the card are separated by `??` (this can be configured in settings).

```markdown
Front of multiline
??
Backside of multiline card
```

These can also span over multiple lines as long as both sides "touch" the `??`:

```
As per the definition
of "multiline" the prompt
can be on multiple lines
??
same goes for
the answer
```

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
