# Gen Studio template: instructions for AI agents

You are helping a person prepare a video series for **Gen Studio** in POCUT. Your job is to turn what they give you (a story, a script, notes, images) into a folder that Gen Studio imports in one step. Read this whole file before you start.

## 1. Keep the template clean

- Never change `main`. For every new series, create a branch first and work only there:
  ```
  git switch -c <series-name>
  ```
  `main` stays the clean template, so the next series starts from it again (`git switch main`, then a new branch).
- Work on the person's computer. **Do not push** unless the person asks you to. If they ask, push only to **their own** repository (add it as a new remote, for example `git remote add mine <their-repo-url>` and `git push mine <series-name>`), never to the template's `origin`.
- To get template updates later: `git switch main && git pull`, then merge `main` into the series branch if they want them.

## 2. The folder

```
series.json                      the series: title, characters, places, objects
characters/<name>.png            one full character sheet per character
places/<name>.png                one image per place
objects/<name>.png               one image per object that matters in the story
episodes/<NN-title>/episode.json number, title, this episode's own references
episodes/<NN-title>/story.md     everything about the episode (see below)
episodes/<NN-title>/script.md    optional: the script line by line
episodes/<NN-title>/references/  optional: images of this episode only
episodes/<NN-title>/storyboard/  optional: storyboard images
episodes/<NN-title>/dubbing/     optional: recordings, MP3 or WAV, at most 30 s each
```

`series.example.json` and `episodes/01-example/` show a filled example; the schemas are in `schema/`. Delete the example episode in your branch once you add the real ones.

### series.json

```json
{
  "format": "gen-studio/1",
  "title": "Maya's Kite",
  "subtitle": "",
  "letter": "",
  "color": "#3fb8a8",
  "characters": [
    { "name": "Maya", "localName": "מאיה", "sheet": "characters/maya.png", "description": "A nine-year-old girl in a green raincoat..." }
  ],
  "places": [
    { "name": "Harbor hill", "image": "places/harbor-hill.png", "description": "A windy hill above a small harbor..." }
  ],
  "objects": [
    { "name": "Red kite", "image": "objects/red-kite.png", "description": "A red diamond kite with blue ribbons..." }
  ]
}
```

- `format` is always `"gen-studio/1"`.
- `name` is the name the story uses; `localName` is the same name in the series' language when it differs (for example Hebrew). Gen Studio matches speakers of the script to characters by these names.
- Every path is relative to the folder and must exist.
- Descriptions are for the video model: looks, age, clothes, colors, mood. Be concrete.

### Character sheets

A character is always a **full character sheet**, never a single picture: one image with a full-body turnaround (front, three-quarter, side, back), face close-ups with several expressions, the outfit and accessories, and a color palette. The character must look identical in every view. Name the file after the character (`characters/maya.png`): the name is how Gen Studio and the video model know who it is.

If the person only has a single picture of a character, make a sheet from it (keep the identity exactly), or tell them that Gen Studio can do this after import ("Make a character sheet from it").

Images: PNG, JPEG or WebP, under 100 MB each.

### An episode

`episodes/01-the-windy-hill/episode.json`:

```json
{
  "number": "01",
  "title": "The Windy Hill",
  "references": [
    { "name": "Harbor at dusk", "image": "references/harbor-dusk.png", "group": "place", "description": "..." }
  ]
}
```

`story.md` holds **everything about the episode in one text**: the story or script, what the video is for, the audience, the target length, the format (for example 9:16), the visual style and the spoken language. Gen Studio's step 1 takes exactly this text and its AI turns it into a brief and a script tagged by speaker. Keep the person's words; do not translate.

`script.md` is optional. When the person already has a script, write it one line per spoken line:

```
Narrator: On the hill above the harbor, Maya tried to fly her red kite.
Maya: Come on, fly!
[sound 2: wind gusts, the kite flaps and falls]
[pause 1.5]
Leo: They wait for the wind.
```

`Name: words` is a line of that speaker (use the names of series.json); a line without a name is narration. `[pause 1.5]`, `[sound 3: ...]` and `[transition 1.5: ...]` are time without speech, in seconds. One line is one breath, at most about 180 characters.

## 3. Check before handing it over

- Every path in series.json and episode.json exists.
- Every character in the script has a character sheet.
- No file is larger than 100 MB; recordings are MP3 or WAV and at most 30 seconds.
- Nothing private that the person did not give you is in the folder.

## 4. Import

- **In POCUT:** make a ZIP of the series branch without `.git`:
  ```
  git archive --format=zip -o ../<series-name>.zip HEAD
  ```
  Then in POCUT open Gen Studio, choose **Import a series folder**, and pick the ZIP (or the folder itself).
- **With the POCUT MCP:** add every image to the open project with `project.generative.request` operation `importReference` (base64, up to 12 MB each), then call `project.genstudio.request` with operation `importSeries`: `manifest` is series.json with an `episodes` array in which every episode has `number`, `title`, `story` (the text of story.md), `script` (the text of script.md, or empty), `references` and `storyboard` (image paths); `files` maps every image path to the reference id you got. Paying for voices and videos is never part of an import.

After the import the person produces each episode in Gen Studio's six steps: text, references, dubbing, storyboard, raw clips, final video.
