---
name: anim-storyboard
description: Create, inspect, and edit Anim Studio storyboards and final video prompts through the Anim MCP tools.
---

# Anim Studio storyboard workflow

Use the connected Anim Studio tools as the source of truth. Begin with `list_storyboards`, inspect candidates with `get_storyboard(projectId)`, and call `select_storyboard(projectId)` before using active-target tools. A selected Storyboard may be edited without being open on screen; `open_sequence_in_editor` requires that it is already open in Anim.

Before creating a storyboard, call `get_system_prompt` with `scope: storyboard`. Follow every returned message and model contract, then pass the returned `promptLease` to `create_storyboard`.

When choosing or switching the video prompt-authoring model, call
`get_system_prompt({scope: "video", modelApiName: ...})` once. Use the Sequence's
`promptModelApiName` (the authoring model), not its execution workflow ID.
Reuse the returned `promptLease` for every Sequence and later edit using that
model, including bulk edits of 50 or more Sequences. Do not fetch the same rules
per Sequence, revision, project, or media change. A previously loaded model's
lease remains reusable when switching back. Reload only for an uncached model,
changed authoring configuration, or `prompt_lease_invalid` after a bridge restart.

Read `load_project_context` and current Sequence data before editing. Follow
current `get_sequence.keyframeGuide` and `get_sequence.generationHandoff` for that
Sequence; never reuse another Sequence's reference guidance from a rules response.
If `mediaVariants` is returned, use the messages and warnings from the branch
matching `get_sequence.hasMedia`; both branches are supplied in the one model
rules response. Follow the returned model-specific rules and pass the reusable
model `promptLease`, current `contextLease`, and latest `expectedRevision` to
`patch_sequence`. On `revision_mismatch`, refresh Sequence data without reloading
model rules.

When the selected video workflow runs MiniMax H3, read the
[MiniMax H3 prompt guide](references/minimax-h3-video-prompts.md). Choose
the Base or REF2VA prompt format from the workflow's real input bindings.
Confirm delivered reference positions and preserve the Sequence's timing
and original dialogue.

Use `list_assets(projectId)` by default instead of loading the full Asset library. Preserve existing prompts, references, ordering, filenames, execution model, and prompt-authoring model unless the user asks to change them.
Use `attach_asset_file` for image, video, or audio references from a local file or HTTP(S) URL. Use `attach_asset_video` for a video directly. Use `list_asset_files` to get the exact `mediaId` and current `fingerprint` before replacing, removing, or reordering files.


Modular authoring uses shared Asset sources. For a modular request, create the
project with `project.defaultPromptMode: "modular"`, common `project.sharedSlots`,
and actual `plan.sequences[].modularSpec.blocks`. Never silently create Freeform
or paste a final provider prompt as modular source. Use `get_sequence.modular`
and `patch_modular_sequence` for source edits; Anim owns the compiled prompt and
reference order.

Read `get_storyboard` and `list_assets(projectId)` once to inspect common slots
and original descriptions. Search the library with `query`, `category`, `limit`.
Write common appearance once in `create_asset.descriptionPromptEn`, or use
`get_asset` then `update_asset({assetId, expectedFingerprint, projectId, patch:
{descriptionPromptEn, sheet}})`. Omitted fields and media remain unchanged.
NEVER fill identical `descriptionOverride` values across 50 Sequences to repair
one missing shared Asset description. A description override is only for a
Sequence-specific variation explicitly requested by the human. Preserve existing
exceptions. Connect or swap shared slots with one `update_storyboard` call.
Anim recompiles dependent prompts, reference order and revisions locally without
an LLM call. Inspect a representative Sequence; do not fetch or rewrite every
prompt. `update_asset` targets the explicit project or selected/open project;
refresh another project by passing its projectId explicitly. On stale
fingerprints, read again. On `asset_updated_project_sync_failed`, the Asset was
saved: read its new fingerprint and retry the same patch/projectId to repair
project prompts, rather than copying descriptions into Sequences.

When `patch_sequence` includes `assetIds`, Anim automatically adds existing referenced Assets to the Storyboard selection in the same write. Do not ask the user to preselect an Asset in the app. If an ID does not exist in the Asset library, report the `asset_not_found` error instead of silently removing it.

Use `insert_sequence(projectId, afterSequenceId?, sequence)` for insertion or append, `swap_sequences` for exchanging two positions, and `delete_sequence` for removal. Storyboards support up to 100 Sequences. Supply optional expected revisions when stale-write protection matters, then re-read the Storyboard after structural changes.

Warnings are advisory. Do not treat `pending-user-approval` as a validation error. Only actual validation errors block approval. Image generation follows the host-native-first policy below; other paid media confirmation follows Anim's existing workflow.


Before planning a scene, read relevant Assets with `list_asset_files(assetId)`, including their character sheets and per-file descriptions, and inspect their original images using `get_asset_file(assetId, mediaId)`. This applies to characters, outfits, objects, locations and visual styles equally. Describe continuity using evidence from those images, not category-specific fixed slots. Keep exact file IDs and the selected image order.

Image generation policy (host-native first):
A request to create an image, first frame, character sheet, reference image or
keyframe uses the current agent host's own image-generation capability by
default: Grok Imagine, ChatGPT image generation, or Codex's native image tool.
A request such as "generate the first frame and apply it as a keyframe" does
not authorize Anim providers, ComfyUI, a local GPU, a user's API keys, paid API
credits, or a separate provider API, even if Anim already has them configured.
The selected video provider or model does not choose the image provider.

Read relevant Asset originals with list_asset_files/get_asset_file and preserve
identity, reference order and continuity. Generate with the host's own tool,
then import the actual resulting image with add_sequence_keyframe(filePath,
position: 0) for a first frame, or update_sequence_keyframe for an existing
start keyframe. Inspect list_sequence_keyframes first to avoid duplicate start
frames. Apply the requested keyframe and re-read it to verify the change;
displaying an image alone does not complete an apply-keyframe request.
For a reusable Asset, use create_asset plus attach_asset_image(filePath).
Use real output paths available to the MCP host; never invent a path. If native
generation or access to its output is unavailable, explain that limitation and
ask the human before switching to ComfyUI or an API. Do not silently fall back.

Anim image generation is opt-in. Before selecting a workflow or starting a
provider job, obtain explicit human authorization for that provider and task.
A human request explicitly naming ComfyUI or Kie.ai for this image task counts
as authorization; do not ask again for approval already granted in scope.
A general image/keyframe request, stored credentials, a saved workflow, prior
approval for another task, or an agent's own preference does not count.
Never bypass this policy with direct HTTP calls, scripts or another tool.

Only after that authorization, use list_image_workflows when needed, then call
generate_image with confirmUserResources: true. ComfyUI requires this even
without a per-call fee because it consumes the user's compute resources.
Kie.ai additionally requires confirmPaid: true after explicit authorization
for the paid request. Never set either flag solely on an agent decision.
Keep exact assetId/mediaId reference order and workflow identity/revision;
poll get_image_generation, inspect get_image_generation_result, and optionally
save_generated_image_asset. These Anim tools are not the default image path.

For an explicitly authorized Anim provider run, use `list_image_workflows` to
inspect installed ComfyUI samples, reference capacity and exact workflow identity
and revision. Text2Image accepts no references; image-guided workflows use an
ordered list of `{assetId, mediaId, note?}`. Use `{reference_1}`, `{reference_2}`,
etc. in the prompt. Missing media, unsupported workflows or reference limits are
errors; do not silently drop or substitute files. Never supply credentials
through MCP.

The returned `recordId` is asynchronous. Inspect `get_image_generation` for
status, then `get_image_generation_result` for the original image. Save useful
character sheets or scene references with `save_generated_image_asset`, including
meaningful `name`, `category` and `sheet` continuity notes. Saving is idempotent
and creates an independent Asset file; attaching it as a Sequence reference uses
`attach_image_asset_to_sequence`, while timeline keyframes use
`add_sequence_keyframe` or `update_sequence_keyframe`. `list_image_generations`
also discovers app-created runs and retained results from earlier sessions. Do
not assume a queued or failed job has a usable image.

To connect a scene to earlier generated footage, call `list_sequence_previous_outputs(sequenceId, projectId?)`, choose an available `generationId`, then call `import_previous_sequence_output(sequenceId, generationId, projectId?, expectedRevision?)`. Anim uses the saved last frame or extracts it from the video and saves it into the start keyframe; existing intermediate/end keyframes stay unchanged. This does not start paid generation. Reload after a revision mismatch and review the sequence because changing keyframes clears approval and the generated prompt. Never substitute a current, later, or foreign sequence result.


Asset sheets and file descriptions must contain only story-relevant information, not a creation log. Read exact
mediaId values with list_asset_files, then use update_asset_file (guarded by
expectedFingerprint) or update_asset.patch.files for a batch. Keep only
story-relevant appearance and role (before/after surgery, viewpoint, identity,
anatomical sides). Remove tool names, page layout, image-creation instructions,
identity-transfer commands and past editing steps. Store creation records in
the separate generationPrompt field, which never enters video payloads.
History reads are opt-in with includeGenerationPrompt=true; do not fetch old
creation logs for ordinary scene authoring. Do not
re-upload images to edit their descriptions; keep media IDs, bytes and order.
