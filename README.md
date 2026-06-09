# SpaceSwap — Custom Space Injector

SpaceSwap is a sleek, modern, web-based utility for replacing regular space characters (` `) in any text with custom character sequences. 

It is designed for injecting invisible Unicode delimiters, zero-width spaces, non-breaking spaces (NBSP), or custom formatting characters (like underscores or middle dots) into text strings.

## Features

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
3. Choose one of the preset replacement characters or type a custom sequence.
4. Click **Run** (or let the auto-trigger process it as you type).
5. View the space replacement mapping in the **Space Map** card.
6. Click **Copy result** to copy the modified text to your clipboard.

## License

This project is open-source and available under the MIT License.
