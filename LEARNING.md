# LEARNING.md

How the non-obvious parts of LearnAI work, so I can answer "why X?" about
them. `TODO(you):` marks reasons only I can give.

## 1. Asking a language model for JSON (`src/services/openai.ts`)

Every call goes to `gpt-4o-mini` through `fetch` on
`/v1/chat/completions`, with `temperature: 0.7` and `max_tokens: 4000`.

- **gpt-4o-mini:** cheap and fast enough to call several times per lesson.
  `TODO(you):` did you compare it with a bigger model?
- **temperature 0.7:** some variety between courses on the same topic, but
  not so random that the JSON format breaks often. (0 = always the most
  likely token, higher = more random.)
- **max_tokens 4000:** a full syllabus or 8-scene storyboard is long. If the
  reply hits this limit, it is cut off mid-JSON, which is the main reason
  the repair step below exists.

The prompts ask for JSON only, but the API is not run in JSON mode
(`response_format` is not set), so the reply can still arrive wrapped in
```` ```json ```` fences or with text around it.

### `extractAndRepairJSON`

1. Remove ```` ```json ```` and ```` ``` ```` fences, trim.
2. Try `JSON.parse`. Done if it works.
3. Otherwise take the outermost `[...]` or `{...}` with a regex.
4. Count `[` vs `]` and `{` vs `}` and append the missing closers.
5. Try `JSON.parse` again; if it fails, the caller uses a fallback.

What this does **not** fix: a reply cut off inside a string (`"Intro to Py`)
or after a comma, since the brackets are appended after the broken part.
It also cannot tell if the closers are added in the right order (`]}` vs
`}]`). And there is no check that the parsed object has the expected
fields; that is a schema check, which this project does not have.

Note: the function still has a leftover unused `closeCurly` variable (it
counts `{` instead of `}`); the code uses `closeCurlyReal` instead.

## 2. Fallbacks (`src/services/openai.ts`, `src/hooks/useLearning.ts`)

| What failed | What the user sees |
|---|---|
| syllabus call or parse | `generateFallbackSyllabus`: a built-in outline with the topic name filled in; if the call itself throws, a 3-lesson outline (Introduction / Fundamentals / Advanced) |
| storyboard call or parse | one 5-second slide, "Welcome to <topic>!" |
| storing slides in `sessionStorage` | the canvas is recorded to a video file with `MediaRecorder` |

The idea is that the chat never shows an empty screen, even when the API
call fails. The cost is that a failure can look like a (bad) real answer.

## 3. Why lessons are `slides://` and not MP4 files (`src/services/videoExporter.ts`)

Rendering a real video in the browser means drawing every frame and
recording it in real time, so a 60-second lesson takes at least 60 seconds
before it can play. Instead, the slide data (a few KB of JSON) is saved in
`sessionStorage` under `video_slides_<id>`, and the lesson "URL" is
`slides://<id>`. The player reads it back and draws frames live.

`sessionStorage` is per tab and is cleared when the tab closes, so lessons
are not kept.

## 4. Drawing text by hand (`src/utils/textToPath.ts`)

Each letter is stored as one or more SVG path strings in `LETTER_PATHS`,
written as pen strokes in a roughly 25 × 30 box. For example `T` is two
strokes: `M 0 0 L 24 0` (the bar) and `M 12 0 L 12 30` (the stem). `M` moves
the pen, `L` draws a line, `C` draws a curve.

A word is drawn by placing each letter's strokes side by side, scaled to
the font size. Characters without a path (punctuation, accents) become a
small rectangle.

## 5. Making a stroke appear over time

The "pen draws the line" effect uses the stroke-dash trick
(`getStrokeDashProperties` in `src/services/whiteboardEngine.ts`):

- set the dash pattern to one dash as long as the whole path
  (`dasharray = L`);
- shift the pattern by `dashoffset = L × (1 − progress)`.

At progress 0 the dash is shifted completely off the path (nothing
visible); at progress 1 it covers the whole path.

## 6. Making the hand follow the pen (`calculatePathPoints`, `getHandPosition`)

1. The browser measures the path: an invisible `<svg><path>` is added to the
   page, `getTotalLength()` gives its length `L`, and
   `getPointAtLength(L × frame / totalFrames)` gives a point for every frame
   at 30 fps. Points are cached per path, duration and fps, because the same
   letters are measured again and again.
2. For a word with several strokes, the action's progress (0–1) is turned
   into "which stroke, and how far along it". Strokes without a duration
   count as 0.1 s.
3. The hand image is drawn at that point, so it moves at the same rate the
   dash reveals the stroke.

## 7. Timing and narration (`src/components/SlideVideoPlayer.tsx`, `src/services/ttsService.ts`)

- The player uses a wall clock: on each `requestAnimationFrame` it computes
  seconds since start, then walks through the slide durations to find which
  slide is current.
- Narration uses `window.speechSynthesis` at `rate: 0.9` (slightly slower than
  normal, for teaching). When the slide changes, current speech is stopped
  and the next slide's script starts.
- Slide length comes from the storyboard's durations, not from how long the
  speech takes. So if a script takes longer to read than its slide lasts,
  the narration is cut off when the slide changes.

`TODO(you):` did you notice narration getting cut off? If so, say how you
would fix it (for example, waiting for the speech `onend` event before
moving on).

## 8. Keeping the API key safe (or not)

Vite only exposes environment variables that start with `VITE_`, and it
puts them into the built JavaScript as plain text. So
`VITE_OPENAI_API_KEY` is readable by anyone who opens the deployed site's
source. That is fine for a local prototype and not fine on the internet; the
fix is a small backend that keeps the key and calls OpenAI on the browser's
behalf.
