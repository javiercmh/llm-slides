# llm-slides

Your LLM writes one HTML file. You give feedback right in it. Nothing to install.

**New here?** The [example deck](https://javiercmh.github.io/llm-slides/examples/2026-12-26-llm-slides.html) is also
the tutorial: slides made with llm-slides that explain llm-slides. It opens in your browser, so you can try everything on it.

![The copied review feedback](docs/copy.png)

## How it works

1. Give your LLM `template.html` and ask for a deck, for example:
   *"Make slides about my project. Follow template.html."*
   The instructions for the LLM are in the comment at the top of the file.
2. Open the new deck in a browser and review it:
   - double-click a text to edit it; **Shift+Enter** starts a new line, **Enter** finishes
   - click once to comment on or remove an element
   - drag things around to sketch a better layout (on a touchscreen, hold briefly first)
   - **Undo** or Cmd/Ctrl+Z takes back the last change
3. Press **C** to copy your changes and comments, and paste them back to your LLM.
   Positions are only a sketch: the LLM works out the layout you mean and rebuilds the slide.
   For small fixes, **Cmd/Ctrl+S** writes edits and removals into the file (Chrome and Edge only).
4. Press **P** to present, with notes, next slide and timer in a second window.
5. Press **Export** to share the deck as a PDF, or as one HTML file with the images inside.

![Presenting with notes](docs/present.png)

## Images

Put them in a folder called `images` next to the deck, and send that folder along with it, or use **Export**.
If an image is missing, for example because you opened only the HTML file on your phone, the slide shows
a placeholder with its description and path. Double-click either one to change it.

## Good to know

- Comments, moved elements and unsaved edits stay in your browser. Moves are never written into the file;
  they disappear once your LLM has changed the slide.
- Comments you copied disappear when you reload the deck after your LLM has updated the file.
  Comments you have not copied yet stay.
- To export one HTML file, the browser may ask you to choose the `images` folder.
- Fonts load from Google Fonts; offline, the deck falls back to local fonts.
- Whole slides are added or deleted in the HTML file, by you or your LLM.

## License

[MIT](LICENSE)
