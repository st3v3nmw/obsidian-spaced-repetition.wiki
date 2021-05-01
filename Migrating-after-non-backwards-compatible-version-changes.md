# Migrating after non backwards compatible version changes

## Version 1.2.0 and lower

Reviewing files has changed from opt-out to the more reasonable opt-in scheme. This caters for people with hundreds of notes. Now you need to tag the notes that you'd like to review (use `#review` by default).
The `sr-review` YAML attribute is now obsolete and should be deleted from the YAML headers that it appears in (previously ignored notes).

## Version 1.1.1 and lower

Please fix any scheduled/ignored notes by changing the YAML attributes from:

1. `due` to `sr-due`
2. `interval` to `sr-interval`
3. `ease` to `sr-ease`
4. `review: false` to `sr-review: false`

This has been done to avoid attribute clashes with other plugins as detailed [here](https://github.com/st3v3nmw/obsidian-spaced-repetition/issues/7).