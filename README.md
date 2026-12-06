# LearnAI

Type what you want to learn ("teach me Python") and LearnAI asks the OpenAI
API for a course outline, then turns each lesson into a short narrated
whiteboard video that plays in the browser: a hand draws the text and
diagrams on a canvas while the browser reads the narration aloud.

It is a front-end-only prototype (React + TypeScript + Vite). There is no
backend, no user accounts and no saved progress between visits.

`TODO(you):` add a screenshot or a short screen recording of one lesson
playing, and one sentence on why you built this.

## What happens when you ask for a topic

1. **Syllabus.** `OpenAIService.generateSyllabus` (`src/services/openai.ts`)
   sends the topic to `gpt-4o-mini` with a prompt asking for 5–8 sections of
   3–6 lessons each, returned as a JSON array. The sidebar shows the result.
2. **Lesson storyboard.** For the current lesson, `generateVideoContent`
   asks for 4–8 scenes as JSON: what to write or draw, and what to say.
3. **Parsing the model's JSON.** The reply is not checked against a schema.
   The code strips Markdown code fences and tries `JSON.parse`. If that
   fails, it cuts out the outermost `[...]` or `{...}` and appends any missing
   closing brackets (a reply cut off by the token limit usually ends
   mid-array). If that still fails, the syllabus falls back to a built-in
   template outline, and the lesson falls back to a single 5-second
   "Welcome to <topic>!" slide.
4. **Slides.** `SlideGeneratorService.generateSlidesFromAI`
   (`src/services/slideGenerator.ts`) turns the scenes into slide objects
   with durations and drawing actions.
5. **Playback.** The slides are saved in `sessionStorage` under a
   `slides://<id>` address, and `SlideVideoPlayer`
   (`src/components/SlideVideoPlayer.tsx`) plays them on a canvas. Text is
   drawn stroke by stroke from hand-made letter paths
   (`src/utils/textToPath.ts`), a hand image (`public/hand_v2.png`) follows
   the pen, and the narration uses the browser's built-in speech synthesis
   (`src/services/ttsService.ts`, rate 0.9).
6. **Follow-up buttons** under each lesson ask the model for a simpler
   explanation (as a new video), a deeper explanation, an example, a practice
   exercise or a course project.

Lesson difficulty is always `'beginner'`. `useLearning.ts` has a comment
saying it could be adaptive, but it is not.

### Video export (mostly unused)

`src/services/videoExporter.ts` first tries cloud video APIs (RunwayML,
Luma, Stability, Pika) if one of their keys is set. Otherwise it uses the
`slides://` player, and only if `sessionStorage` fails does it record the
canvas to a video file with `MediaRecorder` (`properVideoGenerator.ts`).
Without those keys, every lesson plays in the in-browser `slides://` player.

`TODO(you):` did you ever run the RunwayML/Luma/Stability/Pika path with a
real key? If not, mark it "untested" here, or remove it.

## Run it

Needs Node 18+ and an OpenAI API key.

```bash
git clone https://github.com/iam-agyenim/Learnai.git
cd Learnai
npm install
echo "VITE_OPENAI_API_KEY=sk-..." > .env    # .env is git-ignored
npm run dev
```

**Run it only on your own machine.** The app calls OpenAI straight from the
browser, and any `VITE_` variable is built into the JavaScript bundle, so a
deployed copy would expose the key to every visitor. A real deployment would
need a small server that holds the key and forwards the requests.

## Project layout

```
src/
  hooks/useLearning.ts         chat state, syllabus, lesson flow, follow-up buttons
  services/openai.ts           all OpenAI calls, prompts, JSON repair, fallbacks
  services/slideGenerator.ts   storyboard JSON -> slide objects
  services/whiteboardEngine.ts path sampling and hand position for drawing
  services/whiteboardSceneGenerator.ts, videoEngine.ts   scene helpers
  services/ttsService.ts       browser speech synthesis wrapper
  services/videoExporter.ts    slides:// storage, optional cloud/MediaRecorder export
  components/SlideVideoPlayer.tsx  canvas player (the largest file)
  components/ui/               shadcn-ui components from the starter template
```

[LEARNING.md](LEARNING.md) explains the parts that are not obvious (the JSON
repair, how the hand follows a path, timing).

## Known problems and limits

- **The API key is exposed in the browser** (see Run it).
- **Model output is trusted.** There is no schema check on the JSON, so a
  reply with the right brackets but the wrong fields can still break a slide.
- **Nothing is saved.** Slides live in `sessionStorage` and disappear when
  the tab closes.
- **Letter paths are hand-made** for A–Z, a–z, 0–9 and space. Any other
  character (punctuation, accents) is drawn as a small box.
- **Unused code is still in the repo:** `adaptiveLearning.ts`,
  `browserVideoGenerator.ts`, `realVideoGenerator.ts`, `SlideRenderer.tsx`,
  `WhiteboardRenderer.tsx` and the empty `openai_temp.ts` are not imported
  anywhere, and the `remotion` packages in `package.json` are never used.

`TODO(you):` what broke or surprised you while building this? (For example:
why the JSON repair step was needed, or why the cloud video APIs gave way to
the canvas player.)

## Credits

Started from a Vite + React + shadcn-ui template. Built with help from AI
coding assistants.
