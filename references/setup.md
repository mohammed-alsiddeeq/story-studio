# Agent Automatic Initialization

This file is for Agent execution. The user only needs to say “automatically configure” and does not need to install Python, open a terminal, copy a draft path, or locate dependent skills. Copying the skill directory is not an installation hook; on the first invocation, check requirements and execute installation after authorization is obtained.

## Select Components and Authorization

| features | Use case | Automatic configuration scope |
| --- | --- | --- |
| `write` | Drafting, fact-checking, topic selection, counting | Configure Python when scripts are needed; text creation does not depend on media tools |
| `storyboard` | Pure-text storyboards and prompts | Same as above; add `asr` for spoken-audio time alignment |
| `images` | Actual image generation | Reuse host tools; install optional imagegen guidance as needed and separately verify image-tool permissions |
| `tts` | Doubao MP3 voice synthesis | Python, `websockets==15.0.1`, FFmpeg/ffprobe; guide the user separately through the Key, voice, and model resource setup in [voice configuration](doubao-voice.md) |
| `asr` | Final-narration transcription | Python, Node.js LTS and npm, Coli, FFmpeg, and ffprobe |
| `draft` | Generate Jianying drafts from existing assets | Python, `pyJianYingDraft==0.3.1`, Pillow, NumPy, native libmediainfo, FFmpeg/ffprobe, draft directory |

Use `draft,asr,images,tts` for “configure all features.” Use `draft` alone to generate drafts from existing assets, and add `asr` if transcription is needed. Writing-only requests do not install Jianying, Node, or FFmpeg. Initialization installs software dependencies only: it does not obtain Keys, activate paid resources, or generate narration, images, or actual projects.

Run `check` first. If the user has requested initialization, all-feature configuration, or automatic installation, or if the same dependencies were authorized earlier in this session, run `install` directly. For ordinary creation requests that encounter missing dependencies for the first time, combine the `check` result and display components and purposes once, offering “Automatically configure and continue (Recommended) / Do not configure.” After the selection is made, the Agent executes the entire process and does not confirm each package repeatedly. When initializing all features, if Jianying is missing on Windows, include the Jianying desktop application in the same selection; do not reinstall it if it already exists. Only offer Jianying installation if project files are being generated and the user has not explicitly declined application installation.

## Native Entry Point: Startable Without Python on the Computer

The Agent runs the following commands according to the operating system, replacing placeholders with the actual absolute paths currently installed. These commands are for the Agent to use, not a to-do list for the user. `check` does not download or write configuration. On a system without Python, it returns a preliminary installation plan; do not treat that preliminary plan as if all steps had been tested.

Windows (built-in Windows PowerShell):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "<skill absolute path>\scripts\bootstrap.ps1" -Action check -Features "draft,asr,images,tts" -InstallJianying
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "<skill absolute path>\scripts\bootstrap.ps1" -Action install -Features "draft,asr,images,tts" -InstallJianying
```

macOS/Linux:

```bash
bash "<skill absolute path>/scripts/bootstrap.sh" check --features draft,asr,images,tts
bash "<skill absolute path>/scripts/bootstrap.sh" install --features draft,asr,images,tts
```

Adjust `features` as needed. Windows `-WithImagegen` and other systems’ `--with-imagegen` install only missing optional guidance skills. When Git is available, reuse it; otherwise, use GitHub’s official HTTPS archive. Preserve upstream licenses and do not overwrite existing skills. Installation guidance does not grant image-generation capability or paid quota. If the host lacks an image tool, the Agent first checks available connections or plugins and asks the user to complete account authorization only when needed; do not collect or write keys.

## Installation Behavior

1. Reuse Python 3.10+ and prefer 3.11. If missing, download the tool from Astral’s official uv releases, verify the SHA-256, and use uv to install a user-specific Python 3.11. Installation files and Python belong in the current user data directory; do not modify the global `PATH`.
2. `asr` requires Node.js 20+ and npm. If missing, obtain the portable Node.js LTS version from the Node.js official download page, verify the official SHA-256, and install it in the dedicated directory. Pin Coli to `@marswave/coli@0.0.20` and use a dedicated npm prefix. Set the tool `PATH` only for the current subprocess.
3. If FFmpeg/ffprobe are missing on Windows, use the Gyan Essentials build listed on the FFmpeg website and verify the publisher’s SHA-256. Install Python media packages in a dedicated venv. Reuse a compatible interpreter directly instead of installing globally with pip. The original library brings runtime dependencies such as `pymediainfo` and `imageio`; verify `MediaInfo.can_parse()` at runtime.
4. On macOS, reuse Homebrew to install `ffmpeg` and `libmediainfo`. On Debian/Ubuntu, reuse `apt` to install `ffmpeg` and `libmediainfo0v5`. Without a package manager or on another system, the Agent chooses an official installation method and continues configuration. If system permissions are insufficient, apply through the authorization flow provided by the host; do not ask the user to run `sudo` or installation commands themselves. If authorization cannot be obtained, preserve completed parts and accurately report the blocker; do not claim everything is ready.
5. When Windows requests a Jianying installation, reuse the existing application directly. If it is missing, silently install it at user scope with WinGet. If WinGet is unavailable, read Microsoft-maintained Jianying manifests, download the vendor installer, verify the manifest SHA-256, and use the declared silent parameters. After installation, detect it again. For installer, network, or system authorization exceptions, the Agent handles official sources; do not blindly retry repeatedly.
6. Resolve the draft directory in this order: explicit parameter, environment, runtime configuration, `currentCustomDraftPath` in Jianying’s `globalSetting`, and existing standard directories. A new Windows installation automatically creates the standard draft directory; other systems may save projects in a dedicated `drafts` directory. If existing Jianying settings still cannot be read, have the Agent inspect the settings and reconcile paths, avoiding manual location searches for the user. Read only relevant plaintext settings and never application credentials or account storage.
7. After completion, rerun the same native entry point `check` and `setup_dependencies.py check`. Verify Python library versions, module sources, APIs, libmediainfo, FFmpeg/ffprobe, the Coli location, and required applications. Before ASR is executed, verify that Coli can run; first transcription may download a model, but initialization does not download models or upload audio and does not call the Volcengine subtitle API.

Scripts are repeatable entry points, not background installation services. When a failure returns `agent_action_required` or `error`, the Agent inspects the current failure, fixes controllable problems, and runs the process again. Do not deliver raw errors, private paths, or manual commands as the final response. Network downloads and software installation occur within the user-authorized scope. System authorization, account login, and tool authorization may still require the user to operate personally.

## Configuration and Verification Scope

Save the dedicated Python, venv, Node, FFmpeg, Coli, cache, and `runtime.json` outside the skill directory in the user data directory `story-studio`. On Windows, use `LOCALAPPDATA`; on other systems, use `XDG_DATA_HOME` or the corresponding user data-directory convention. `runtime.json` records only `python`, `coli_bin`, `drafts_root`, and `tool_dirs`. `STORY_STUDIO_CONFIG` can change the configuration location, but never write it into skill source code.

`JY_PROJECTS_ROOT` and `COLI_BIN` can override the corresponding tool and directory. Export, rendering, and handoff checks automatically launch the configured Python and set the current process tool `PATH`; do not modify user or system global environment variables or the source code of other skills.

`ready` means only that the selected dependency checks passed. It does not mean that image-generation authorization was obtained, the ASR model was downloaded, or the draft was accepted in Jianying. The current complete production chain targets the Windows desktop version of Jianying China; native installation entry points and file-generation capability on macOS/Linux do not mean that complete Jianying desktop export is verified. Every actual project must still inspect assets, timelines, keyframes, and previews in the target Jianying application.

Ready TTS dependencies do not mean that the Doubao Key, quota, and voice are usable. Continue to [voice configuration guidance](doubao-voice.md); do not treat successful installation as verification that a paid API call passed.

Sources: [uv Python management](https://docs.astral.sh/uv/guides/install-python/), [Node.js](https://nodejs.org/en/download), [FFmpeg](https://ffmpeg.org/download.html), [Gyan builds](https://www.gyan.dev/ffmpeg/builds/), [WinGet manifests](https://github.com/microsoft/winget-pkgs/tree/master/manifests/b/ByteDance/JianyingPro), [pyJianYingDraft](https://pypi.org/project/pyJianYingDraft/0.3.1/), [Coli](https://github.com/marswaveai/coli), [imagegen](https://github.com/openai/skills/tree/main/skills/.system/imagegen).
