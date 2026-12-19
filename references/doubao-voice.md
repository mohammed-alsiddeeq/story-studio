# Doubao Voice and Subsequent Production

Use this file when the user requests voice synthesis, conversion of copy to MP3, or a complete spoken-audio workflow that does not yet have final narration. Do not synthesize audio while only maintaining the skill; do not copy personal voices, credentials, draft paths, or aspect ratios from other skills.

## User Workflow

Final manuscript → choose Doubao voice synthesis or provide existing narration → configure and confirm the voice → MP3 → local Coli SRT and text-audio review → timed storyboard → illustrations → Jianying draft.

Preserve the three main switches for writing, illustration, and Jianying draft. Voice synthesis is an independently callable connection step; record `voice_mode=doubao`, `provided`, or `none`. For a writing-only request, deliver the manuscript and indicate that Doubao voice synthesis can continue afterward; do not send a paid-request prompt. If the user explicitly declines voice synthesis, do not ask again.

If a spoken-audio workflow lacks usable final audio for the current project, first follow [the two-path selection in the main entry point](../SKILL.md#缺少最终配音时必须先给出两条路径): proactively offer both “configure Doubao and have the Agent generate an MP3” and “the user provides the final MP3 for this project.” Saying only “There is no audio; please provide an MP3” does not satisfy the guidance. If the user asks only for illustrations and a Jianying draft and does not mention voice synthesis, still give the prompt. Do not ask again after the user has selected a method or already has usable audio. Do not trigger voice-selection prompts when only maintaining the skill. Projects that prohibit reuse of old materials must not use old narration.

After selecting Doubao, follow the configuration steps below. Do not require the user to generate a file in other software first. After selecting a provided voice, receive the file or path and have the Agent perform Coli transcription. While awaiting the selection, continue only with work that does not depend on audio, and do not assume consent for synthesis by default. If a final MP3 already exists and may be used for the current project, verify it and transcribe it directly without charging for synthesis again.

## Information Required for the First Configuration

Explain the following three items to the user once, and combine the questions for the project voice, illustration style, and quantity where possible. Do not ask again for information already provided.

| Configuration item | Where the user obtains it | Purpose |
| --- | --- | --- |
| Voice API Key | [Doubao Voice Console API Key Management](https://console.volcengine.com/speech/new/setting/apikeys) | Corresponds to `X-Api-Key`; key used for the voice service |
| Speaker ID | [Voice Console](https://console.volcengine.com/speech/new) voice library | Exact voice identifier; do not substitute the displayed voice name. Confirm that the account is authorized to use the voice. |
| Model resource `resource_id` | Select according to activated services and voice | Use `seed-tts-2.0` for standard 2.0 voices; use `seed-icl-2.0` for voice-cloning 2.0 |

“Model” has two different fields: the required `resource_id` determines the service resource, while `req_params.model` is an optional sub-model parameter for voice cloning. The official current documentation gives `seed-tts-2.0-standard` as the default sub-model. Do not pass `model` for standard voices. Pass it for cloned voices only when the user explicitly selects it or the console requires it. Do not use an Ark text-model ID, App ID, subtitle key, or voice ID as `resource_id`. Do not require users of the new API Key to provide an App ID or Access Token as well.

The user must activate the voice service and ensure that resources are available; the Agent is responsible for configuring the local calling endpoint. Whether a voice and resource are compatible is determined by the account console and real API responses, not merely by names. Never clone an unspecified person’s voice or create a voice-cloning task by default.

Use the following prompt if needed:

> The manuscript is finalized, and we can proceed to generate Doubao voice synthesis. Please activate the corresponding service in the voice console and provide the voice API Key through the host’s secure input/key configuration entry. Also tell me the voice speaker ID and model resource (standard 2.0 or voice cloning 2.0). I will configure it and generate the MP3, then continue with Coli transcription, illustrations, and the Jianying draft. An existing final voice recording can also be reused directly.

## Agent-Performed Configuration

First, check/configure `features=tts` according to the [initialization process](setup.md). If transcription and draft generation are also needed afterward, use `tts,asr,draft,images`. The Agent installs missing Python, websockets, and FFmpeg dependencies; do not ask the user to execute commands. Dependency installation does not require a voice Key and does not send paid-test requests.

Read the API Key first from the host-secured `DOUBAO_TTS_API_KEY` configuration. Check only whether it exists and never display the value. Do not request that the user paste the Key in public chat. If the user has already provided the Key through an available confidential channel and agrees to store it on the current computer, the Agent may use `--key-stdin` with `voice_settings.py` to write it to a dedicated credential file through standard input. Never place the Key in a command parameter, shell history, project JSON, or logs. `--prompt-key` is for an interactive terminal that the host can directly supply with hidden input; do not require the user to open a terminal themselves. If secure input is unavailable, direct the user to the host key/environment-variable panel; do not claim that it is configured.

Run the following with the Python absolute path recorded during initialization:

```text
"<configured Python>" "<skill absolute path>/scripts/voice_settings.py" check
"<configured Python>" "<skill absolute path>/scripts/voice_settings.py" configure --speaker "<user speaker ID>" --resource-id "<user-selected resource_id>"
```

Add `--model` only when a voice-cloning voice explicitly requires a sub-model. To save an authorized Key, add `--key-stdin` to the configure command and pass it through process standard input; do not use `--api-key` with the actual key. Saving only the voice settings while the Key is absent returns a not-ready state, but the voice settings remain saved. `check` is offline; it reports only whether the Key exists, non-secret voice parameters, and `network_verified=false`.

Save voice parameters to `story-studio/voice.json` in the user data directory, separate from `runtime.json`. Optionally save the Key in the same dedicated directory: use a current-user DPAPI-encrypted file on Windows, or a local private file with mode `0600` on macOS/Linux. Explain this before saving. If the user does not want it saved, reuse the host key environment variable directly. Source directories must reject writes for these configurations; never include the user data directory in releases, packages, or commits.

## Current-Project Confirmation and MP3 Generation

For every new project, before the first synthesis, display the exact speaker ID, `resource_id`, optional `model`, speech speed (default `0`), volume (default `0`), and narration scope. If the user has explicitly confirmed those voice settings for this generation, do not ask again. A previously saved configuration is only a candidate and must not replace confirmation for the current project. After confirmation, record the settings in the project `voice.json` without the Key. Read only the finalized manuscript text aloud. `source.txt` stores the original manuscript, and `narration.txt` stores the actual content sent for synthesis. Whether titles or annotations are read is handled according to the current request.

```text
"<configured Python>" "<skill absolute path>/scripts/doubao_tts.py" --text-file "<project>/narration.txt" --output "<project>/narration.mp3" --dry-run
"<configured Python>" "<skill absolute path>/scripts/doubao_tts.py" --text-file "<project>/narration.txt" --output "<project>/narration.mp3" --voice-confirmed
```

`dry-run` verifies only local text and voice parameters. It does not read the Key or access the network, and success does not verify authentication or quota. Add `--voice-confirmed` only after actual confirmation is obtained. The script uses the V3 bidirectional WebSocket API from the user-specified documentation and must not silently switch to SSE, legacy authentication, another voice, or another service.

The script sends the complete text as a character-lossless stream, and considers the service finished only after `SessionFinished` and receipt of audio. It then performs complete decoding verification with `ffprobe` and `ffmpeg` and retains any failed partial output for diagnosis. The script outputs MP3 and a same-name `.voice.json`, recording the text hash, voice, protocol, audio hash, and duration, but never the Key. It does not overwrite an existing MP3 by default. For the same manuscript and voice, check for an existing successful file first to avoid charging again.

Transmission chunks are not a promise of the service’s total length limit. For very long copy, first verify the current official limit. When multiple sessions are truly needed, the Agent splits the text by sentence or paragraph, preserves order, text, and hashes, continues only with segments that have not succeeded, and must not summarize, omit, or truncate sentences. Merge independent MP3 segments with the `ffmpeg` concat demuxer; never concatenate files binary-wise. Fully decode the final merged audio again, and have Coli recognize only the final version.

For authentication, quota, resource, or voice errors, stop at the voice stage, explain the exact gap, and preserve the completed manuscript. Network timeouts or incomplete streams may have incurred charges. The script does not retry automatically. The Agent should first inspect the partial output, existing MP3, and console request status, and determine clearly whether resynthesis is needed. If MP3 succeeds but later transcription or image generation fails, continue only with the downstream steps.

## Continue with Transcription, Illustration, and Draft Generation

1. Verify that the MP3 fully decodes, that the beginning and end of the manuscript are intact, and that proper names, pronunciation, and omissions are handled correctly. Do not claim to have listened to it unless it was actually reviewed. Then call the Coli script in the built-in [illustration module](../modules/history-image/GUIDE.md), recognize the final MP3, preserve the audio hash and raw result, and correct transcription errors against the manuscript.
2. Use the actual SRT and surrounding context to determine storyboard timing. Disambiguate repeated sentences; do not divide duration evenly by character count or shot count. Actual image generation must still follow this request’s illustration switch, style, and quantity selections.
3. Call the built-in [draft module](../modules/render-history-video/GUIDE.md), pass the same MP3 version, verified SRT, storyboard, and actual images, and preserve the project aspect ratio. The default remains `9:16`; do not inherit `16:9` from reference skills. Subtitle positioning is not the same as on-screen subtitles.

Doubao is responsible only for TTS here and always sets `enable_subtitle=false`. Subtitles use local Coli; do not call or restore the disabled Volcengine subtitle API or its credentials. When delivering MP3, SRT, images, and drafts, distinguish actual generation, structural verification, listening review, and Jianying preview scope.

Protocol and parameters: [User-specified Doubao bidirectional WebSocket official documentation](https://docs.volcengine.com/docs/DoubaoVoice/bidirectional-streaming-text-to-speech-websocket?lang=zh), [official protocol attachment](https://portal.volccdn.com/obj/volcfe/cloud-universal-doc/upload_5ec6e28945592c909158dc1e2cf9a89c.zip), [websockets client documentation](https://websockets.readthedocs.io/en/15.0.1/reference/asyncio/client.html). This project implements the required binary frames and process itself and does not embed source code from the official protocol attachment.
