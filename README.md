# SpaceSwap — Custom Space Injector

SpaceSwap is a sleek, modern, web-based utility for replacing regular space characters (` `) in any text with custom character sequences. 

It is designed for injecting invisible Unicode delimiters, zero-width spaces, non-breaking spaces (NBSP), or custom formatting characters (like underscores or middle dots) into text strings.

## Features

- **AI Paraphraser (QuillBot Style)**: Rewrite your input text directly inside the tool using 4 different modes:
  - **Standard**: Good general-purpose rewriting that preserves meaning.
  - **Fluency**: Focuses on improving grammar, flow, and readability.
  - **Formal**: Rewrites text in a more professional and structured style.
  - **Creative**: Produces more varied and unique phrasing (ideal for creative writing).
- **Preset Space Replacements**: Quick access to common replacements:
  - **LRM + Space**: Left-to-Right Mark with space, useful for bypasses or formatting.
  - **Zero-Width Space**: Zero-width space (`&#8203;`) to split words without visible spaces.
  - **NBSP**: Non-breaking space (`&#160;`) to prevent automatic line wrapping.
  - **Underscore**: Standard underscore (`_`).
  - **Middle Dot**: Middle dot/interpunct (`·`).
- **Live Counter**: Track characters and space count in real-time.
- **Space Map**: Visual highlighter that maps where the original spaces were and how they got replaced.
- **Diff Statistics**: Detailed metrics on the replacement counts, length changes, and delta.
- **Responsive Premium UI**: Beautiful dark mode interface styled with custom glassmorphism and modern fonts (IBM Plex Mono & IBM Plex Sans).

## How to Use

1. Open `index.html` in any web browser.
2. Paste your text into the **Input** box.
3. (Optional) Choose a paraphrasing mode (Standard, Fluency, Formal, Creative) and click **Paraphrase** to rewrite your text. Use **Undo** if you want to revert to the original text.
4. Choose one of the preset replacement characters or type a custom sequence.
5. Click **Run** (or let the auto-trigger process it as you type).
6. View the space replacement mapping in the **Space Map** card.
7. Click **Copy result** to copy the modified text to your clipboard.

## License

This project is open-source and available under the MIT License.
