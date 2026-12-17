# VoiceStudio

**Turn a script and photos into a narrated video. No cloud AI subscription required.**

![VoiceStudio workflow: script and photos become timed narration and scenes, then a captioned MP4.](voicestudio-workflow.png)

[Run your first video](#make-your-first-video) · [Ask a question](https://github.com/jimsteen911/voicestudio-ios/discussions) · [Report a problem](https://github.com/jimsteen911/voicestudio-ios/issues/new?template=bug_report.yml)

Choose how the script sounds and how the photos move. VoiceStudio synthesizes the narration, uses scene markers in your script to time the slideshow, and exports a finished MP4 with optional captions and background music.

## What you control

| Narration | Video |
|---|---|
| Voice, language, and speaking speed | Widescreen, vertical, or square format |
| Separate voices for dialogue | Photo changes timed to the script |
| Custom pronunciation for names and uncommon words | Pan and zoom, crossfades, or fade to black |
| On-screen captions | Optional background music |

## Make your first video

Use a copy of the repository you can edit and run workflows in. Files committed to a public repository are public, so use materials you are comfortable sharing.

1. **Add your script and photos.** Save your script as `story.txt` and put the images in `photos/`. Use `[photo: filename.jpg]` before each scene you want a photo to follow. Match the filename exactly.
2. **Make the voiceover.** In GitHub, open **Actions → Make voiceover → Run workflow**. Enter `story.txt` as the script file and choose your voice settings. Select `dialogue` if your script uses multiple speakers. Wait for the run to succeed.
3. **Make the video.** Open **Actions → Make slideshow → Run workflow**. Choose your aspect ratio and transition settings. Set photo timing to `scenes` to follow the script, or `equal` to display the photos in filename order for equal lengths of time. Turn captions on if you want them. Leave the music field blank for narration only.
4. **Download the MP4.** After the run succeeds, open **Artifacts** on the run page and download **slideshow**. Unzip it to open `slideshow.mp4`.

The slideshow uses the latest successful voiceover run. Finish one story before starting the voiceover for another.

## How the script controls the photos

```text
[photo: 01.jpg]
The workshop was quiet when the power went out.

[photo: 02.jpg]
Then the radio on the far bench started playing.
```

With `scenes` timing, `01.jpg` appears during the first passage and `02.jpg` takes over when the second begins. To change how a word is spoken, add an entry such as `Siobhan = shiv-awn` to `pronounce.txt`.

## Offline production

The goal is to run the complete production workflow offline with Python on Linux and other supported hardware. The quick start above uses the working GitHub Actions version, where rendering happens on a GitHub runner. Local installation and supported hardware will be documented as they’re verified.

Workflow designed by **jimsteen911**.

## License

VoiceStudio's original software is offered under the [PolyForm Noncommercial License 1.0.0](LICENSE). Copies previously released under [Apache License 2.0](https://github.com/jimsteen911/voicestudio-ios/blob/83a717092b786c919bd74b4c87d78f9e0e840e67/LICENSE) retain their existing license grants. Third-party components remain subject to their respective terms in [NOTICE.md](NOTICE.md).
