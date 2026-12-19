# Project Records and Versioning

Save `STORY_PROJECT.json` in the user project directory. This record supports continuation and locating assets; users do not need to fill it out manually, and it is not an automatic execution plan. Do not migrate or rename existing storyboard formats or user directories; reference them in this file instead.

## Suggested Structure

```json
{
  "schema_version": 1,
  "project_name": "Current project name",
  "track": "biography",
  "content_mode": "factual",
  "writing_profile": "yuling-characterstory",
  "style_id": null,
  "aspect_ratio": "9:16",
  "voice_mode": null,
  "last_request": {
    "stages": {"write": true, "illustrate": false, "draft": false},
    "image_mode": null,
    "scope": "Deliverables or shot numbers explicitly requested this time"
  },
  "artifacts": {
    "manuscript": null,
    "facts": null,
    "audio": null,
    "srt": null,
    "storyboard": null,
    "semantic_review": null,
    "plan": null,
    "draft_result": null
  },
  "progress": {},
  "issues": []
}
```

- Use `null` for empty paths; do not put an expected filename into an existing artifact. An actual artifact may be `{ "path": "manuscript.txt", "sha256": "actual file hash" }`; include only hashes that were actually calculated. Use paths relative to the project directory or absolute paths consistently.
- `last_request.stages` describes only the current operation scope and is not inherited automatically in the next request. If the user does not propose a new stage, infer intent from words such as “continue,” “add illustrations,” or “redo the draft.” Preserve only project settings and reusable outputs.
- Record `writing`, `voice`, `storyboard`, `images`, `timing`, `semantic_review`, and `draft` in `progress` as needed. Status values may be `pending`, `draft`, `verified`, `needs_review`, or `blocked`. Clearly state the completed scope, for example which shot numbers were generated. Do not use `verified` without actual verification.
- `voice_mode` may be `doubao`, `provided`, or `none`. Save voice parameters, confirmation evidence, manuscript text, and audio hashes in the project `voice.json` or in a same-name `.voice.json` beside the audio. `artifacts.audio` references only a genuinely generated or provided file. Do not save API Keys or copies of credential files.
- `track` and `writing_profile` indicate the subject and writing style respectively; `style_id` is the illustration style. When writing is disabled, the first two fields may be empty. If illustration is disabled and images are only being reused, do not ask for the style again.
- `content_mode` distinguishes `factual`, `legend`, `fictionalized`, and `fiction`. For folk stories with multiple versions, record the selected version and the scope of adaptation.
- Existing upstream fields such as `timing_basis`, `text_audio_review`, `storyboard_status`, and per-shot `observed_content` remain in the original `STORYBOARD.json` or `semantic_alignment.json`. Reference them from this file rather than maintaining another set of cut points.

## Change Invalidation Scope

| Change | Must be rechecked |
| --- | --- |
| Final manuscript or final audio changes | Text-audio differences, subtitle source, storyboard boundaries, and downstream draft; newly added facts require additional verification |
| SRT correction or timing change | Corresponding tokens/cues and cut points; do not redistribute timing based on new character counts |
| Single-shot image replacement | Shot semantics, period characters, composition, and adjacent cut points; update the actual image hash |
| Shot-boundary change | Manuscript coverage of adjacent shots, timing evidence, applicable image range, camera movement, and draft |
| Cover-only change | Cover review only; no need to redo the manuscript timeline |

When changing files, preserve old assets and drafts and use a new transcription/edit version directory. Overwrite a specified file only when the user explicitly requests it; do not treat the same filename as the same version.

## Stage Handoff

- Writing only: the manuscript and fact record are sufficient. Do not create false SRT, storyboard, or draft statuses.
- Illustration only: accept an existing finalized manuscript and final audio. Complete pure-text requests as `text_only`; do not imply that an unaligned draft is ready for spoken-audio illustration generation.
- Draft only: accept externally provided images and storyboards. Verify sources, text-audio alignment, and actual images before adding evidence; the original writing module does not need to be marked complete first. Record a missing cover as optional and do not let it block progress.
- Full workflow: after writing, if final audio is unavailable, follow [Doubao voice synthesis](doubao-voice.md) to configure and confirm the voice and generate an MP3 before building the real timeline. While voice synthesis is not ready, preserve the manuscript, usable storyboard drafts, and gaps. If MP3 already exists, reuse it without charging again and do not create a “precise draft” from estimated timing.
- If a stage is explicitly disabled but its output is missing: report the specific file or shot gap, stop downstream actions that depend on that gap, and continue independent work. Do not ask again about switches already made explicit.

When delivering, distinguish work completed in this request, reuse of existing work, and items still pending. Users do not need to understand internal JSON fields.
