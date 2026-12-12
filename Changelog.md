# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-wildcard-composer-neo/releases).

## v0.1.0 - First Release

A Category → Item picker for inserting `__wildcard__` tokens into the prompt in Forge Neo, instead of hunting through folders or typing them by hand. Requires [sd-dynamic-prompts](https://github.com/adieyal/sd-dynamic-prompts) to resolve the tokens at generation time.

- **Cascading picker**: one Category dropdown feeding an Item dropdown
- **Auto-categorization** of every scanned wildcard, with whole composed-scene wildcards detected structurally
- **Manual override**: a Categorize panel to fix a wrong guess, which always wins over the heuristic
- **Live rescan** of the wildcards folder without reloading the UI
- **Fully decoupled**: insertion is client-side, so it cannot affect sd-dynamic-prompts or other prompt extensions
