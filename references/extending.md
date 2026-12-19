# Adding a New Track or Writing Style

History narration, the Yuling character-story style, and three existing illustration styles are already integrated. Folklore is an extensible track, not an existing dedicated DNA. Do not create empty modules, fabricated corpora, or unverified capability claims.

## When the Current User Requests Folklore

First determine whether the user has specified a story version, region, or source clearly. Separately label folklore, historical events, and literary adaptations. For ordinary creation, use the provided version or sources actually consulted; it is not necessary to wait for a dedicated skill to be established. Record `track=folklore` and `writing_profile=general-folklore`, and explain that this is ordinary writing rather than an already distilled style. If no version is specified and differences would alter the main storyline, ask the user; do not combine incompatible versions and call the result the original story.

Illustrations may reuse a confirmed style, but distinguish historical appearance research from legendary settings: supernatural or fantasy characters and fictional scenes must follow the selected story version or user settings, not be presented as historical photographs or verification conclusions. The spoken-audio, storyboard, image-semantic, and draft workflows still apply.

## When Truly Extending a Module

1. Register the track, `writing_profile`, scope, and actual rule files in the root entry point. Add only guidance that changes decisions for that track. One track may have multiple profiles; do not lock a style to a genre.
2. When source corpus or a user-provided style is available, distill it according to evidence and preserve source boundaries. If not, do not claim that it has been distilled. Do not automatically apply Yuling’s female hardship arc to ordinary people, men, or other eras.
3. A new writing profile handles writing style only; the illustration `style_id`, three-stage switches, and project handoff continue to reuse the existing mechanism. For a new illustration style, register it in the illustration module and maintain a separate `styles/` file.
4. Maintain each module independently within this directory and use relative resource paths. Do not publish or modify other installation directories unless explicitly requested.
5. Validate real paths such as writing only, storyboard only, draft only, combined production, missing narration, replacement of a single shot, and version changes. Do not infer that independent use is established merely because switches are declared.

## Built-In Module Sources and Runtime Dependencies

| Built-in path | Source and purpose |
| --- | --- |
| `modules/history-writing/` | Historical-writing rules, 57-source corpus, and search/count tools |
| `modules/characterstory-writing/` | Character-writing DNA and actual source corpus; originals are not factual evidence |
| `modules/history-image/` | Storyboards and three styles, cover references, Coli transcription, and allocation checks |
| `modules/render-history-video/` | Semantic and pacing verification, push/pull camera movement, Jianying export, and local rendering for explicitly requested cases |

The built-ins are resources for use; they do not include the original directory’s Git history, cache, or original skill discovery entry points. The directory containing `GUIDE.md` is the module’s script and resource baseline. After the original skill directory is removed, the built-in rules and corpus remain accessible. Configure external dependencies selectively according to the [initialization process](setup.md): Python 3.10+, media libraries, `ffmpeg/ffprobe`, local Coli, and `pyJianYingDraft` required for drafting. Illustration generation reuses currently available tools and optional imagegen guidance; do not save keys or redundantly implement a client.

If a backend is missing, report the exact dependency. Do not describe “rules and assets are built in” as “there are no external dependencies.”
