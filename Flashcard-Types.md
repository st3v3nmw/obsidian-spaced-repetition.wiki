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

```markdown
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

```markdown
As per the definition
of "multiline" the prompt
can be on multiple lines
??
same goes for
the answer
```

## Cloze cards

You can easily add cloze deletion cards using `==highlights==` or `**bolded text**`. Highlighted text or bolded text become cloze deletions. \
These can be turned on or off in settings.
