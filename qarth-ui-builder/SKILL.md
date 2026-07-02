---
name: "qarth-ui-builder"
description: "Build Qarth-framework Unity UGUI panels and matching UI scripts from reference images for the Seikami project. Use when creating or restyling UI prefabs under Assets/ResAddressable/FolderMode/UI/Prefabs, especially with a supplied effect image, panel name, prefab path, or Qarth AbstractPanel script path."
metadata:
  short-description: "Build Qarth Unity UI prefabs from images"
---

# Qarth UI Builder

## Purpose

Create or restyle Unity UGUI prefabs for this Qarth-based project from an effect image while preserving runtime script bindings and project conventions. The user must provide an effect image, a panel name, and a target prefab path. If script generation is requested, the user must also provide or confirm a UI script path.

## Fixed Project Roots

- UI sprites: `Assets/ResAddressable/FolderMode/UI/Sprites`
- UI prefabs: `Assets/ResAddressable/FolderMode/UI/Prefabs`
- UI scripts: `Assets/Scripts/Game/UIScripts`
- Qarth UI framework: `Assets/Qarth/Scripts/Engine/UI`

Resolve these paths relative to the Unity project root, which may be nested under the current workspace, such as `UnityProject/IdleFactory`.

## Inputs To Require

- Effect image or screenshot.
- Panel name, for example `SignPanel`.
- Target prefab path, for example `Assets/ResAddressable/FolderMode/UI/Prefabs/SignPanel/SignPanel.prefab`.
- Optional script path when the user asks to create or update UI logic.

If any required input is missing, ask for only the missing item before editing.

## Workflow

1. **Load context.** Use `unity-skills` plus `unity-ui`, `unity-prefab`, `unity-asset`, `unity-component`, `unity-scene`, and `unity-script` as needed. For code flow or framework questions, use CodeGraph first. Read `references/qarth-ui-conventions.md` before generating or modifying UI scripts.

2. **Scout existing assets.** Search `Assets/ResAddressable/FolderMode/UI/Sprites` for likely sprites by panel name and visual keywords. Prefer exact panel folder sprites, then shared `Common`, `Bg`, and related panel folders. Inspect candidate images when visual matching matters.

3. **Protect existing prefabs.** If the requested prefab already exists, do not directly replace it. Create a sibling prefab named `<PanelName>_new.prefab`; if that exists, use `<PanelName>_new2.prefab`, then increment. Use the old prefab as a structural reference by copying/instantiating it, preserving serialized fields, root components, button wiring, and child templates. If the requested prefab does not exist, create a new prefab at the requested path.

4. **Build through Unity serialization.** For complex UI, prefer a temporary Editor helper script that uses `PrefabUtility`, `SerializedObject`, `RectTransform`, `Image`, `Text`, `Button`, and layout components. Execute it through Unity, save the new prefab, then delete the helper script and its `.meta`. Avoid hand-editing YAML except for very small, safe inspections.

5. **Preserve logic contracts.** Keep existing component names and serialized references whenever scripts already depend on them. If you add new required fields, update both script and prefab references in the same pass. For repeated item templates, keep one inactive or runtime-hidden template and let code instantiate clones unless the existing system uses static children.

6. **Match the image.** Recreate visible structure: root background, header/banner, close/back controls, content boards, repeated cells, buttons, labels, masks, and icon/value groups. Use stable anchors, pivots, `sizeDelta`, grid/layout groups, and stretch rects so the UI scales predictably. For every visible `Text`, match font size, alignment, spacing, outline/shadow treatment, and color from the reference image as closely as practical; do not default all text to white.

7. **Generate scripts only when requested.** Use `AbstractAnimPanel` for normal animated panels. Use `[SerializeField] private` fields for bound UI controls. Bind listeners in `OnUIInit`, open mask/dependencies and refresh data in `OnPanelOpen`, clean state in `OnClose`, and close via `HideSelfWithAnim` plus `OnPanelHideComplete -> CloseSelfPanel`.

8. **Validate.** Refresh assets, wait for Unity compilation, check console/compile errors, inspect hierarchy/prefab serialized references, and capture a screenshot when useful. Remove temporary Editor scripts and generated verification screenshots before final response unless the user asked to keep them.

## Text Styling

- Default UGUI `Text.font` to the project font asset named `MainFont.ttf`. Search the Unity project for an exact `MainFont.ttf` asset and assign that `Font` object on newly created or restyled `Text` components. If `MainFont.ttf` is missing, keep the existing font where possible and report the missing asset in the final caveats.
- Default UGUI Text.fontStyle to FontStyle.Normal unless the reference image or UI semantics clearly require emphasis such as bold, italic, or bold italic.
- Choose each `Text.color` from the reference image or nearby UI context. Use sampled or visually estimated colors for titles, labels, disabled text, price/value text, warning text, and button text instead of using white as the blanket default.
- When preserving an existing prefab, keep intentional existing font/color choices if they already match the reference or are required by the UI logic; otherwise update them to the `MainFont.ttf` and reference-matched colors.

## Prefab Strategy

- Existing target: copy/reference old prefab, save edits to `_new` prefab.
- Missing target: create new root prefab with `RectTransform`, `Canvas`, `CanvasGroup`, `GraphicRaycaster`, framework `UIElement` when present in comparable prefabs, and the panel script if requested/available.
- Scene instance already unpacked: it may be used as a staging object, but still save to the `_new` prefab unless the user explicitly asks to overwrite the old prefab.
- Do not delete or revert user changes. If unrelated dirty files exist, ignore them.

## Script Strategy

When script work is requested, follow the detailed conventions in `references/qarth-ui-conventions.md`. Prefer adapting an existing nearby panel script over inventing a new architecture. Keep gameplay logic minimal when the request is visual-only.

## Final Response

Report the created/updated prefab path, any script path changed, validation results, and important caveats such as placeholders, missing sprites, or runtime-only cloned content.

