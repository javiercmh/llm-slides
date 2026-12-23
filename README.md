# llm-slides

Your LLM writes one HTML file. You give feedback right in it. Nothing to install.

![The copied review feedback](docs/copy.png)

## How it works

1. Give your LLM `template.html` and ask for a deck, for example:
   *"Make slides about my project. Follow template.html."*
   The instructions for the LLM are in the comment at the top of the file.
2. Open the new deck in a browser and review it:
   - double-click a text to edit it
   - click once to comment on or remove an element
3. Press **C** to copy your edits, removals and comments, and paste them back to your LLM.
   For small fixes, **Cmd/Ctrl+S** writes edits and removals into the file (Chrome and Edge only).
4. Press **P** to present, with notes, next slide and timer in a second window.

![Presenting with notes](docs/present.png)

## Good to know

- Comments and unsaved edits stay in your browser until you copy or save them.
- Fonts load from Google Fonts; offline, the deck falls back to local fonts.
- Whole slides are added or deleted in the HTML file, by you or your LLM.

## License

[MIT](LICENSE)
