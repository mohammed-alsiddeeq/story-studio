# Biography Story Writing Adaptation

The dedicated profile is currently `yuling-characterstory`, sourced from characterstory-writing. Its primary style is based on the true historical stories of Yuling, a real woman. Other account manuscripts added later do not automatically mean that this style has been re-distilled and validated, nor does it justify automatically expanding the applicable audience.

## Reading and Execution

1. Read [Fact and Style Priority](fact-and-style.md) first. Use the person’s name, core events, target word count, and number of episodes in the series directly from the request when available; without a series requirement, do not force the story into two or three episodes.
2. Read [the character module](../modules/characterstory-writing/GUIDE.md), its Writing-DNA.md, Opening-Hook-DNA.md, Article-Structure-Template.md, Language-DNA.md, and Writing-Perspective-and-Cognitive-Framework.md. The Visual-Style-Guide.md is a reference for titles and pacing; it does not replace the choice of illustration style.
3. Verify the person’s life, timeline, and key turning points first, then select hooks and structures supported by the facts. Do not force an unsupported “hardship—perseverance” arc. Where possible, use verified events and explain that the original template does not fit. For people outside the scope of this dedicated style, write a general biography according to the user’s request, record `writing_profile=general-biography`, do not claim to use the validated Yuling style, and do not force a switch back to historical analysis.
4. Follow the fact rules for precise numbers and scene details. Apply the “three no-omissions” template requirements only when the evidence and the user’s request allow them. Do not invent numbers or experiences merely to satisfy a template.
5. Arrange the background, rise, turning point, and ending according to the single episode or series structure. For a series continuation, prioritize reading the existing episodes to avoid repeating an event that has already been fully explained or introducing incorrect continuity in age or identity. When no previous episode material is available, do not invent a “recapping” transition.
6. Save plain text only, and use `modules/history-writing/scripts/history_tool.py count` to check the word count. For an exact “N-word” requirement, follow N strictly; for “approximately N words,” default to a ±5% range, and the user’s convention takes precedence. Do not claim to have completed a character-library duplicate check using low-similarity results from the history library. When necessary, compare the actual referenced character manuscripts.

## Resource Boundaries

- Preserve the original texts in the module corpus/ as references for writing style and topic selection. Read them selectively according to the current person and writing style; do not load every file by default.
- Read Topic-Strategy-DNA.md only when choosing a topic. Refer to Commercial-Integration-Node-DNA.md only when the user explicitly requests commercial content; it is not part of a default spoken-audio task and must not be added automatically.
- Gender, hardship, and propagation calls in templates are conditions of a specific style, not global rules for every character-story genre. Connect new styles separately according to [the extension guide](extending.md).
