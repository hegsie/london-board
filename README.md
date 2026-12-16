# Our London Board

A live London travel board for a 20-minute live coding lesson. Type a postcode and the page shows the next
buses and tubes nearby, straight from TfL. During the lesson the class votes on upgrades, which the teacher
builds live with Claude Code: DLR trains, walk time to each stop, and when to leave the house.

The whole site is one file, `src/index.html`. Phones fetch live data straight from postcodes.io and TfL,
so there's no server to run.

## Files

| File | What it is |
|---|---|
| `src/index.html` | The starter page: buses within 400 m and tubes within 1.2 km. DLR (build 1) and river boats (a spare) are set up but switched off. This is what Azure serves |
| `CLAUDE.md` | Rules for Claude Code in the lesson: the three builds, the walk-time and leave-time maths, test postcodes, safety |
| `docs/Our-London-Board-lesson.pptx` | The lesson slides: the loop, the 20-minute script, the three builds and their maths, the postcode guide, then teacher notes (prompts, fixes, safety, setup checklist). Speaker notes hold what to say |
| `docs/MENTIMETER.md` | The Mentimeter slides with DLR wording, talking points, and what students will see for their postcode |
| `qr-code/` | QR codes for the site: `site-qr-poster.png` to print or show on the board, `site-qr.png` and `site-qr.svg` for Mentimeter slide 1 |
| `lesson-fallback/index-walk-and-leave.html` | The finished page with all three builds done and tested. It isn't deployed, because it's outside `src` |

## Before the lesson

1. **Settings:** at the top of the script in `src/index.html`, `defaultPostcode` is the school's postcode (`E3 2AE`).
   A free TfL key from api-portal.tfl.gov.uk is set as `tflKey`. 30 phones on school Wi-Fi share one
   internet address, and TfL allows about 50 requests a minute without a key and 500 with one.
   A wrong key makes every TfL request fail, so test it. Because the key lives in client-side HTML, treat it
   like a library card rather than a secret, and rotate it on api-portal.tfl.gov.uk after the lesson series.
2. **Test from school Wi-Fi:** check that `api.postcodes.io` and `api.tfl.gov.uk` load through the school filter,
   and confirm the Mentimeter edit link requires your login and open-ended results aren't public.
3. **Azure:** Create a resource → Static Web App. Plan **Free**. Source **GitHub**, this repo, branch `main`.
   Build preset **Custom**: app location `./src`, API location blank, output location blank.
   Azure adds a GitHub Actions workflow and deploys. Don't edit that workflow during the lesson.
4. **Time a deploy:** make a tiny change, push it, and time it until the site updates. Remind students to
   pull-to-refresh on their phones once a build goes live, and not to tap Go repeatedly during a 429 cooldown.
5. **Mark the starter**, so you can reset after each class:

   ```bash
   git tag starter && git push origin starter
   ```

## Try it locally

On macOS / Linux:

```bash
python3 -m http.server 8000 -d src
```

On Windows:

```powershell
python -m http.server 8000 -d src
```

Then open http://localhost:8000 (use Ctrl+F5 / Cmd+Shift+R after edits to bypass browser cache). Use your browser's phone view at 360 px wide.

## Fallback during the lesson

Copy `lesson-fallback/index-walk-and-leave.html` over `src/index.html`, then commit and push.
`defaultPostcode` (`E3 2AE`) and `tflKey` are already set in the fallback file — only change
`getReadyMinutes` (default `3`) if needed to match the class poll.

## After the lesson

Undo the class's builds with new commits, without rewriting history:

```bash
git revert --no-edit starter..HEAD && git push
```

(Or, to reset only `src/index.html` cleanly in one commit: `git checkout starter -- src/index.html && git commit -m "Reset starter for next class" && git push`.)

The site is back to the starter a minute or two later.
