# llm-slides

**An HTML slide template for decks written by an LLM and reviewed by you, right on the slides.**

Getting slides from an LLM is easy. Explaining what to fix is not: "on slide 4, change the second box on the right".
With llm-slides, you open the deck in your browser, edit texts, comment on elements and drag things around.
Then you copy your feedback, which names every element, and paste it back to your LLM.

![You ask, your LLM writes one HTML file, you review it in the browser and paste your feedback back, until you present or export it](docs/flow.svg)

- **One file:** the slides, the review and presenting tools, and the instructions for the LLM are all in it.
- **Nothing to install:** no account and no server, just a browser and an LLM that can edit files.
- **Plain text:** keep your decks in Git and see what changed in each round.

**[Open the tutorial](https://javiercmh.github.io/llm-slides/examples/2026-12-26-llm-slides.html)**, an example deck made with
llm-slides that explains llm-slides. You can try everything on it: your changes stay in your browser.

**[Watch the video tutorial](https://www.youtube.com/watch?v=gHzf0T3SzyY)** (6 minutes, with subtitles).

## How to use it

1. Download [`template.html`](template.html), give it to your LLM and ask for a deck, for example:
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

What your LLM gets when you paste:

![The copied review feedback](docs/copy.png)

What you see when you present:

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
