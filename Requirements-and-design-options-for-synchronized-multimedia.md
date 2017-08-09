## Requirements

The requirements here outline what is necessary to provide a comprehensive reading experience for users who interact with content in a non-visual way. We must look further than a simple audio stream version of a book to meet these needs. 

### Essential requirements

Organized by content type

#### Text supplemented with pre-recorded audio narration
* Use the navigation document to reach a point in the content document, and start audio playback from there
* Move around the text content and have the audio playback keep up. E.g. 
  * Previous/next paragraph
  * Previous/next page
* Support multiple granularities of navigation, switchable on the fly by the user. E.g. 
  * Paragraph
  * Sentence
  * Word or phrase
* Start playback by clicking a point mid-page
* Speed up/slow down the audio
* Text chunks are highlighted in sync with the audio playback, at the chosen granularity
* Text display keeps up with audio. E.g. start audio playback and have the pages turn automatically.
* Selectively filter out content based on semantics ("skippability" in the DAISY world)
* Jump out of complex structures and back into the reading flow ("escapability" in the DAISY world)

#### Pre-recorded audio narration only (no text document)

In addition to the above applicable requirements,

* Navigate using nav doc
* Navigate at finer granularity such as paragraph
* Reading system functions such as bookmarking and annotation should continue to function


### Advanced requirements

Organized by content type

#### Video supplemented with text transcript
* Select a point in a text transcript to jump to that part of the video
* Search the text of the transcript


#### Text supplemented with sign-language video

#### Video supplemented with descriptive audio


## Design

### Requirements

The solution must

* be able to be validated
* integrate as seamlessly as possible into a WP/PWP
* use existing web technologies as much as possible

### Ideas

* Structured sync points
  * Supplemental media 'overlay' has granularity and structure
  * What we already do in EPUB3 with SMIL
* Flat list of sync points
  * Use the text content to inform reading system about granularity and structure
  * May not be the best for audio-only
* Referring to clips in timed media
  * Start/end points (like in SMIL)
  * Just list the start points
  * One-liner reference with url + clip times all in one string
* Referring to text
  * Url + ID
  * XPath
  * How could we reference content at the character level to support fine granularity

## Misc. Notes

There are many cases where pre-recorded audio is preferable to synthesized speech:
* Users with cognitive disabilities who may not process TTS as well
* Not all languages have a corresponding TTS engine
* Allows for high production quality (professional voice actors)

## References

### Skippability

DPUB a11y:  
https://www.w3.org/TR/dpub-accessibility/#skippability

EPUB 3 Media Overlays:  
http://www.idpf.org/epub/31/spec/epub-mediaoverlays.html#sec-skippability

### Escapability

DPUB a11y:  
https://www.w3.org/TR/dpub-accessibility/#escapability

EPUB 3 Media Overlays:  
http://www.idpf.org/epub/31/spec/epub-mediaoverlays.html#sec-escabaility

### Time / clock values

EPUB 3 Media Overlays:  
http://www.idpf.org/epub/31/spec/epub-mediaoverlays.html#app-clock-examples

SMIL 3:  
https://www.w3.org/TR/SMIL3/smil-timing.html#q22

TTML 2:  
https://www.w3.org/TR/ttml2/#timing-value-time-expression

VTT 1:  
https://www.w3.org/TR/webvtt1/#collect-a-webvtt-timestamp

Readium 2 / Media Fragments URI:  
https://github.com/readium/readium-2/blob/master/media-overlay/syntax.md  
https://www.w3.org/TR/media-frags/#naming-time