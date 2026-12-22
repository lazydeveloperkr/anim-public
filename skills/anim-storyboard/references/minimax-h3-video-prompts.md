# Write MiniMax H3 video prompts with Anim MCP

Use this guide when the selected video workflow runs MiniMax H3. Base
text/keyframe mode and full-reference mode have different prompt structures.
Choose the structure from the workflow's input bindings and the media it will
actually receive.

## Read the Sequence and its inputs

1. Select the Storyboard and read `load_project_context` and `get_sequence`.
   Inspect `durationSeconds`, `shots`, `promptMode`, `promptModelApiName`,
   `keyframeGuide`, `generationHandoff`, and the selected reference files.
2. Load `get_system_prompt(scope: "video", modelApiName: ...)` with the Sequence's
   configured `promptModelApiName` when that model's rules are uncached.
   Reuse its `promptLease` across Sequences. For a ComfyUI workflow,
   `comfyui-workflow` identifies the execution route. Use the actual H3
   workflow to choose the H3 prompt format and the configured authoring model
   to obtain the lease. Surface a conflict if the active rules require an
   incompatible final format.
3. Use `referenceMediaIdsByAsset`, `list_asset_files`, and `get_asset_file` to
   identify the selected files and inspect the originals you need.
   `get_sequence_visual_context` is useful for viewing images. Use the current
   `keyframeGuide` and Anim's **What the model receives** reference-order view
   to verify delivered positions when the workflow packs frames or applies a
   reference budget. The visual-context response lists ordinary previews
   before individual keyframes, so its array indexes can differ from the
   delivered positions.
4. Use the Sequence's established shot plan and effective output duration.
   Confirm the workflow's supported frame inputs and media limits before
   assigning reference labels. Ask for the delivered order if it cannot be
   determined from the available context.

## Choose the H3 prompt format

| Mode | What the workflow receives | What to describe |
| --- | --- | --- |
| T2VA | Text only | Establish the scene and build the full visual and audio timeline. |
| I2VA | One image bound to the first frame | Begin in that composition and describe what happens next. |
| FL2VA | Images bound to the first and last frames | Describe the movement, camera work, and intermediate states connecting the frames. |
| L2VA | One image bound to the last frame | Establish a plausible opening and lead into the supplied ending. |
| REF2VA | Images, video, or audio in reference slots | State which features each reference contributes and when they appear. |

An image in a REF2VA reference slot may guide the opening composition. A
first-frame binding in a Base workflow anchors the actual opening. In a
workflow that packs timeline images, an opening image and a sheet of later
keyframes occupy two image positions. Describe the sheet's panels in their
delivered order and use their times from `keyframeGuide`.

### Base text and keyframe modes

Use these three fields in order.

1. `integrated_multimodal_description`
2. `overall_soundscape`
3. `non_diegetic_music`

T2VA begins with the first field. For I2VA, FL2VA, and L2VA, prepend the matching
alignment line from the [official Base guide][base] and then a blank line.
Bind the opening at `0.00` seconds. Write the effective end time with two
decimal places and use the actual final shot number. For an eight-second
one-shot FL2VA clip, Picture 1 binds to Shot 1 at `0.00` and Picture 2 binds
to Shot 1 at `8.00`. The body below follows that alignment line.

```text
integrated_multimodal_description: [Shot 1] A locked wide shot frames a potter beside a sunlit window. She lifts the blue cup from the workbench, rotates its handle toward the light, and sets it beside the window. The camera holds as her hand leaves the frame and the cup settles in the final composition.

overall_soundscape: The pottery wheel hums softly in the background. The cup makes a dull tap as it touches the wooden sill.

non_diegetic_music: N/A
```

### REF2VA full reference mode

Use these six fields in order.

1. `subject_definitions`
2. `summary`
3. `retention_analysis`
4. `detailed_description`
5. `overall_soundscape`
6. `non_diegetic_music`

Use `<Subject N>` for reusable visible content and cite its source. Bind
`<Picture N>`, `<Video N>`, and `<Audio N>` to the actual delivered inputs,
with numbering starting at 1 independently for each media type. A subject can
draw its appearance from one image and its movement from a video. Reuse the
same subject label throughout. Assign an audio label when the workflow
actually exposes that audio for use. A video's soundtrack alone does not
establish a separate audio binding.

Start `summary` with the task tag from the [official REF2VA guide][ref], such as
`[reference generation]`. In `retention_analysis`, choose a marker for each
defined role. For instance, `fully_preserved` can apply to a coat's appearance
while `attribute_transfer` describes a motion applied to a new subject.
For audio, `reference` guides delivery or texture and `fully_copy` specifies
reusing the actual track. Follow the workflow's audio capabilities. When an
image is used solely as the source for a subject, cite it inside that subject's
definition. Give it its own entry when it also anchors an actual composition.

In this eight-second example the confirmed inputs are one image of a courier
and one audio clip to guide the courier's voice.

```text
subject_definitions:
<Subject 1> is the courier in <Picture 1>, wearing a rust-colored coat and carrying a black canvas satchel.
<Audio 1> supplies the courier's low register and measured speech.

summary:
[reference generation + audio reference] <Subject 1> crosses an empty platform and speaks with the vocal delivery of <Audio 1>.

retention_analysis:
<Subject 1>: fully_preserved - keep the coat, satchel, and facial appearance.
<Audio 1>: reference - match the vocal delivery for the new line.

detailed_description:
A live-action station scene uses cool morning light.
[Shot 1] In a medium-wide shot, <Subject 1> crosses from left to right. The camera tracks alongside as the satchel settles against her hip.
[Shot 2] At 00:03.500, the camera cuts to a close-up. <Subject 1> (S1) stops beside the station sign, glances down the tracks, and says in the measured voice of <Audio 1>, <d>[Korean] 아직 안 왔어요.</d> Her gaze stays fixed on the tracks until the end.

overall_soundscape: Footsteps echo briefly beneath a low station hum.

non_diegetic_music: N/A
```

## Timing, language, and saving

- Write the description in English. Preserve the original wording and
  punctuation of dialogue, lyrics, and visible text. Keep IDs such as `(S1)` stable
  across cuts. Put spoken words inside `<d>[Language] ...</d>` and put the
  speaker and delivery outside that tag.
- Begin the opening with `[Shot 1]` and omit its timestamp. Add strictly
  increasing cut times in `MM:SS.mmm` for later shots, within the effective
  clip duration. For each shot, describe what appears and changes, how the
  camera moves, and what is heard. Separate environmental sound from music
  added for the audience. Use `N/A` for audience music when it is absent.
- In Freeform, save the authored text with `patch_sequence`. Pass
  `patch: {prompt: ...}`, the latest `expectedRevision`, the current
  `contextLease`, and the model's `promptLease`. In Modular, edit blocks
  and slot bindings through `patch_modular_sequence` with `contextLease`
  and `expectedRevision`. Inspect its compiled output and diagnostics
  before relying on the H3 section layout. Preserve the Sequence mode unless
  the user requests conversion.
- Re-read the saved or compiled prompt and run `validate_sequence`. Also
  check field order, label bindings, and timing against the H3 guide. Anim's
  Sequence validation covers its own contract. Use the existing generation
  confirmation if the user asks to execute.

## Official MiniMax guidance

- [Base prompt guide for T2VA, I2VA, FL2VA, and L2VA][base]
- [Full-reference prompt guide for REF2VA][ref]
- [MiniMax H3 repository and prompt-writing skill][upstream]

MiniMax provides an optional authoring skill that can be used alongside Anim
MCP. The install command is documented in the upstream repository.

```sh
npx skills add https://github.com/MiniMax-AI/MiniMax-H3 --skill h3-prompt-writing
```

MiniMax's hosted H3-Context-IR API can rewrite free-form multimedia
instructions into the structured prompt used by H3. For a local H3-Base
workflow, author that structure with the guides or the prompt-writing skill.

[base]: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md
[ref]: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md
[upstream]: https://github.com/MiniMax-AI/MiniMax-H3
