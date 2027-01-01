# Our 2026, hello 2027

A little pixel-art website looking back on 2026 and welcoming 2027.

## What's inside

- **Hello:** a pink pixel sky with bunnies and a cocker spaniel (click them, they talk).
- **Letter:** click the envelope to open a letter with a photo in the corner.
- **Our flights:** a globe you can spin and zoom with both Flighty passports.
  Blue is Charles, pink is Wictim, purple is the flights taken together.
  Tap any city to fly in and see a pixel landmark; Vienna, Belgrade and Prague
  also have photo stacks.
- **2027:** a month tracker, a countdown and a wish list for the new year.

## Files

- `index.html` is the whole site: styles, script, map data and text are all in it.
- `photos/` holds the trip photos the page shows.

## Running it

Open `index.html` in a browser, or host the folder with any static host
(GitHub Pages works out of the box). It needs an internet connection for the
pixel fonts and the globe's drawing library, which load from public CDNs.

## Changing text or photos

All the words, flights, places and wishes live near the top of the script in
`index.html`, in the `DEF` object. Edit the text there, or add a photo to
`photos/` and list it under the right city's `photos`.
