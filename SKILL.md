---
name: story-studio
description: Produces Chinese content about historical subjects and real people, with on-demand execution of writing, Doubao voice-over, storyboarding, image generation, and Jianying draft creation. It supports automatic dependency initialization and continuation of existing projects. Use it when users mention story-studio or Story Workshop, or request an end-to-end workflow for these topics, including scripts, voice-over, visuals, and Jianying drafts. The existing writing styles are historical narrative and Yuling-style stories about real people. Other verticals, such as folktales, can be expanded.
---

# Story Studio

One entry point for starting writing, image generation, and Jianying draft creation according to the current request. Three switches control the delivery scope; set the content vertical, writing style, and visual style separately. The skill includes the required corpus, reference images, rules, and scripts, and reads them as needed.

## Installation and first use

On first use or when a dependency error occurs, read [Dependency Initialization](references/setup.md) first. The agent executes the native launcher check for the current stage: `scripts/bootstrap.ps1` on Windows and `scripts/bootstrap.sh` on macOS/Linux. Always call them using the actual absolute skill path; do not assume that Python is already available on the machine. Writing-only or plain-text storyboard work can proceed without the scripts or media components.

If installation is required but the user has not authorized it, present the missing components together and offer a one-time choice: **“Configure automatically and continue”** or **“Do not configure now”**. Do not ask the user to run commands, copy paths, or install components one at a time. If the user has explicitly requested initialization, one-click setup, or automatic installation, execute the relevant install steps directly and do not ask again. The agent completes downloads, installation, draft-directory discovery, and verification, then resumes the original task. Reuse any components that are already available. Handle dependency installation and creation switches separately; initialization does not generate a creative deliverable.

The launcher configures a user-specific Python when Python is missing, then installs Node.js, FFmpeg, media libraries, and Coli as needed. Windows users may also install Jianying if it is missing. For installation failures, the agent investigates and fixes the underlying issue. Only explain required user actions when the system genuinely lacks authorization, account login, or tool permissions. Do not turn a failure into a list of manual commands. Image-generation authorization must be verified separately; merely finding documentation does not mean the tool is available. Copying the directory does not trigger installation; the first invocation performs the check.

Export Jianying drafts directly with the Python library `pyJianYingDraft==0.3.1`; no additional draft skill is required. Available image generation can use the host image tool. `imagegen` is an optional guidance skill. Coli is a local transcription CLI. For dependency details and authorship, see [README](README.md).

After initialization, replace every `python`, `python3`, or `py -3.11` example in all modules with the absolute Python executable path recorded in the external `runtime.json`. Do not assume that a portable installation has been added to the global `PATH` or that a `py` launcher exists.

## Interpret this request

Accept natural language and Chinese-style switch names; do not require the user to provide JSON. Enable only stages explicitly requested. If no stage is requested, leave it disabled. The most recent explicit switch takes precedence. If the skill is named but no task is specified, briefly ask which task to perform; do not enable every stage by default.

| Switch / internal key | Scope | What it can accept when disabled |
| --- | --- | --- |
| Writing / `write` | Topic selection, source verification, drafting, revisions, hooks, and word-count checks | A draft already supplied by the user |
| Illustration / `illustrate` | Storyboarding, prompts, or actual image generation, according to the mode below | Existing storyboards and images |
| Jianying draft / `draft` | Asset verification, necessary text/audio alignment, timeline, camera movement, and draft export | Existing upstream products or products produced in this request |

- “Writing only” -> enable only `write`.
- “Illustration only” -> enable only `illustrate`.
- “Create a Jianying draft from existing assets” -> enable only `draft`.
- “Write a draft and generate 20 images” -> enable `write` and `illustrate`.
- “Write, illustrate, and create a Jianying draft end to end” -> enable all three stages, but still verify final voice-over prerequisites.
- “Add illustrations and create a draft” includes actual image assets, so it may enter `generate` mode.
- “Only create storyboards/prompts, then create the draft” does not authorize image generation. If images are missing, deliver the completed portions and identify the gaps.
- “Continue illustration” or “Regenerate shot 8 only” enables only the stage requested this time. Inherit confirmed settings and available assets from the current project; do not reuse a previous all-enabled scope.
- If switches clearly conflict with natural-language instructions, clarify the conflict and proceed independently with parts that do not depend on the conflict. Obtain nonessential settings from the current project or module defaults; do not ask for confirmation at every stage.
- Disabling a stage does not make its existing assets unusable. If required assets are missing, do not silently enable writing, image generation, voice-over, or a local MP4. Continue work that is enabled and independent of the missing assets.

For new projects or continuation across stages, read [Project Records and Versions](references/project-state.md). Use an existing user directory directly. If no directory exists, create a clearly identifiable project directory in the current workspace. Never write creative outputs into the skill directory.

## Verticals and writing styles

Only select a writing branch when writing is enabled. Infer it from the user's description first. For example, “Write a story about Qin Yi in Yuling’s style” is sufficient; do not ask again. Real people can also be written using historical narrative. The person's name does not itself force a character-story style.

| Content vertical | Writing style / `writing_profile` | When to read |
| --- | --- | --- |
| History / `history` | Historical narrative / `historical-narrative` | Read [Historical Writing](modules/history-writing/GUIDE.md), then its index to read the DNA, five related drafts, historical verification, and word-count tools |
| Biographical story / `biography` | Yuling character story / `yuling-characterstory` | Read [Biographical Writing Adaptation](references/biography-writing.md) first, then [Character Story Module](modules/characterstory-writing/GUIDE.md) and the DNA it references |
| New verticals such as folktales | No dedicated profile is built in yet | When the user explicitly proposes a new vertical, read [Vertical Expansion](references/extending.md). Use the story version specified by the user for ordinary creative work, identify the nature of the output, and do not claim that a dedicated style has been distilled |

Before writing every real historical or biographical draft, read [Fact and Style Priority](references/fact-and-style.md). Facts supported by evidence take priority over stylistic requirements. Exact numbers, quotations, and hardship scenes in character templates must not be invented.

The structure and ending rules for historical and character styles apply independently and must not be mixed.

Stop at the corresponding deliverable when only a topic or introduction is requested. Save final prose separately and verify it according to the user's counting convention. If no convention is specified, use the historical module's Unicode alphanumeric counting rule. Save fact sheets, timelines, and sources in the project; do not write them back into the corpus automatically.

## Voice-over handoff

The three main switches remain separate; voice-over is an independently callable handoff step. After a final draft is approved, offer to continue with Doubao voice-over. If the user provides only text or explicitly declines voice-over, do not send a synthesis request.

### When final voice-over is missing: always provide two paths first

For any narrated task that requires audio alignment and does not already have a usable, current final voice-over, read [Doubao Voice Configuration and Production](references/doubao-voice.md) the first time the gap is identified. Prompt the user to choose from the following two paths. **This rule also applies when the user says “use this draft for illustration and a Jianying draft” without explicitly mentioning voice-over. Do not stop after merely replying, “The audio is missing; please provide an MP3.”**

1. **Configure Doubao voice and have the agent generate the MP3.** Explain that a voice service must be activated, that the voice API key must be configured through the secure entry point, and that an accurate speaker ID and model resource `resource_id` must be provided. The agent checks and configures the local invocation environment, confirms the voice, resource, speed, and reading range for this project, and synthesizes the audio. For cloned voices, record the optional model and `resource_id` separately; do not inherit the user's personal default voice.
2. **The user provides the final MP3 for this project.** Accept a file or local path. The agent verifies the audio, transcribes it locally with Coli, and compares it against the full script before continuing with timed storyboards, illustration, and draft creation. Do not require the user to manually produce an SRT file.

Ask directly: “Which voice-over method should we use for this project: configure Doubao voice and let me generate the MP3, or provide the final MP3 for this project yourself?” Also explain that the key must be configured through the secure entry point and must not be pasted into chat.

If the user has provided usable audio, selected one of the paths above, or confirmed parameters for this project's voice-over, reuse that choice and do not ask again. While a choice is pending, continue work that does not depend on audio. Do not synthesize by default or send a paid request until a choice is received. This rule does not apply to maintaining this skill, independent illustrations, covers, static text-image products, or clearly audio-independent text storyboards. If the user asks to remake everything or prohibits reuse of old assets, treat the project as having no usable final voice-over for this request and do not substitute an old-project audio track.

Before synthesis, confirm the exact voice, resource, speed, and reading range for this project. Do not ask again for parameters already confirmed this time. Read the key only from the host's secure configuration or a dedicated credential store outside the skill directory. Never write the key into the project or open-source files. The user must activate the service, obtain the key, and authorize the voice. The agent performs dependency installation and local configuration. After configuration, synthesize the MP3 from the final draft, then run Coli transcription, storyboarding, illustration, and draft creation. Prefer reuse of an existing final audio track.

Voice-over configuration does not independently enable illustration or draft creation that the user did not request, nor does it restore the Volcengine subtitle service.

## Illustration

Read [Illustration Module](modules/history-image/GUIDE.md) only when `illustrate` is enabled. Three modes are preserved:

| Request | `image_mode` | Delivery boundary |
| --- | --- | --- |
| Split the script into shots and provide prompts for another AI | `storyboard` | Complete storyboard and independent prompts; no image generation |
| Improve existing storyboard prompts | `prompt` | Preserve shot numbers and boundaries; no image generation |
| Generate images, fill gaps, or revise images | `generate` | Generate only the specified range and verify actual image outputs |

If the user asks only for illustration and the scope cannot be determined, ask whether they want storyboard prompts or actual images. While waiting, analyze the full script and historical era. Prompts, proposed image filenames, and model fields do not constitute authorization to generate images.

Use a separate `style_id` for the illustration style: `historical-realism`, `historical-comic`, or `monochrome-narrative`. If the project has not selected a style, ask before proceeding. While waiting, prepare unstyled draft work; never choose a style based on the writing style, content vertical, or the old folder name.

Before actual image generation, read [Script Visual Style Reference Library](modules/history-image/references/style-reference-library.md), select references from the confirmed style group, and inspect them. When supported by the tool, pass the images to it and establish the project's main visual baseline. Verify the first image against that baseline before continuing. Record reference IDs, intended uses, and whether each reference was actually passed to the tool. Historical-comic and monochrome-narrative styles have six in-body references each. Historical realism currently uses text rules or a reference matched for this project. Library characters must not replace the identity and historical-era evidence for the current project; covers use separate cover references.

For narrated projects, follow: **final draft -> Doubao voice-over or existing final audio -> local Coli transcription and verification -> timed storyboard -> image generation -> editing according to the table below**. Existing, verified subtitles for the current voice-over may be reused. If audio is missing, guide the user according to the voice-over handoff rules. Until configuration or voice selection is confirmed, prepare a draft that is awaiting alignment but do not invent timestamps. Independent illustrations, covers, static text-image assets, and plain-text storyboards follow module exceptions.

Preserve the module's cover rules: for complete `generate` requests, handle the cover according to the selected style. Monochrome narrative uses no cover by default. Storyboard/prompt-only requests do not produce covers, and gap-filling does not regenerate an existing cover. The user-specified image count and instruction not to include a cover take precedence. Before the first actual image generation, ask according to the module whether opening and ending frames are needed. If unanswered, do not add those assets and do not block authorized in-body images.

## Jianying draft creation

Read [Draft Module](modules/render-history-video/GUIDE.md), along with its semantic verification, pacing, and Jianying instructions, only when `draft` is enabled. The user may invoke story-studio directly; internal calls export through this skill.

- Reuse existing scripts, audio, SRT files, storyboards, and images. When illustration is disabled, existing images may still be aligned through necessary Coli transcription, text/audio alignment, and semantic verification; do not write a new script or generate new images.
- Use the upstream-verified displayed `start/end` values and image mappings; do not redistribute timings evenly. The first shot starts at 0 seconds, and the last shot covers the complete voice-over. Actual images must match the current narration's characters, era, and events.
- If images are missing or incorrect, or key timing lacks evidence, complete diagnostics and feasible fixes, clearly mark gaps, and do not deliver the result as a verified product. Do not silently invoke image generation. A missing cover does not block a body-scene draft.
- Before export, run the configured Python with `"<story-studio-directory>/scripts/check_handoff.py" "<version-directory>/plan.json" --review "<version-directory>/semantic_alignment.json"`. This tool checks consistency across the plan, image versions, and semantic records; it does not replace manual image inspection or text/audio verification. If the exit code is nonzero, fix the issues before exporting.
- Default to portrait 1080x1920 at 30 fps, the full voice-over, and no visible subtitles. Reuse module rules for zoom/pan and cut points; the user's explicit request takes priority. Subtitles used for alignment do not imply that they must appear on screen.
- By default, export only a Jianying draft. Unless the user explicitly requests a local MP4, do not automatically switch to an FFmpeg render if Jianying is unavailable.
- Export drafts directly with `pyJianYingDraft==0.3.1`. Prefer `--drafts-root` for the draft directory, then `JY_PROJECTS_ROOT` or the external runtime configuration, and finally read Jianying's draft-location settings. For a new installation, use the standard directory. If an existing custom configuration remains unrecognized, the agent checks Jianying's settings directly rather than asking the user to copy a path. Complete missing dependencies through the automatic initialization workflow.
- Use a new version and new draft name for revisions. Do not overwrite the old draft by default. Do not automatically operate the Jianying 10.x MP4 export.

## Shared constraints and delivery

- Coli is the local subtitle path. Do not call the Volcengine subtitle API, restore its credentials, or fabricate precise timings from character ratios.
- Built-in modules are working copies of this skill. In module text, “this skill directory” means the module directory containing the `GUIDE.md`; `<story-studio-directory>` means the top-level skill root. Execute scripts using actual absolute paths.
- The stage scope and fact rules in the top-level entry take priority over module defaults. A single example or validation result does not establish a new vertical as a verified capability.
- This skill does not include the author's account or synchronization authorization. Creation or maintenance does not automatically push, publish, or modify other installations.
- Skill source code, examples, and corpus indexes may contain only generic parameters and relative library paths. Do not store the user's real name, computer username, contact information, account identifiers, private file locations, credentials, or session records. Read runtime configuration from current parameters, the external environment, or tool configuration; do not write it back into the skill directory.
- Initialization saves configuration and dedicated tools in the current user's data directory. Do not modify global environment variables or source code for other skills, and preserve existing drafts by default. Native media libraries on macOS/Linux may be installed through the system package manager. Handle required system authorization according to the actual environment. If downloads fail or versions are incompatible, repair the specific issue rather than silently switching implementations.
- Deliver file links based on actual completion, distinguishing scripts, storyboard prompts, generated images, and drafts. Explain pending audio, missing images, or unresolved issues. Do not mark disabled stages as completed.
- Before delivery, inspect and correct the three to five most likely issues: switching across boundaries, mixing facts or writing styles, mismatched audio/image versions, character or era drift, and timeline or asset loss. Use evidence from word counts, coverage, timings, and actual outputs. Do not treat file existence or passing numeric checks as content acceptance.

## Invocation examples

```text
Use $story-studio to write only a character-story narration draft about Qin Yi, in Yuling's style, approximately 1500 words.
```

```text
Use $story-studio to generate a Doubao MP3 from this final draft, then create Coli subtitles, 20 historical-realism illustrations, and a portrait Jianying draft. If voice configuration is missing, guide me through providing the API key, voice ID, and model resource.
```

```text
Use $story-studio with writing disabled, illustration enabled, and Jianying draft creation disabled.
Use this project's final draft and final audio, in monochrome-narrative style, split it into 20 shots, and deliver only the storyboard and prompts.
```

```text
Use $story-studio to turn the existing images, storyboard, and voice-over in this folder into a Jianying draft.
Writing disabled, illustration disabled, no subtitles.
```