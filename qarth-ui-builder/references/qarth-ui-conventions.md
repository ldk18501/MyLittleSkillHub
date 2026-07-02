# Qarth UI Conventions

Load this reference before creating or modifying UI scripts for Qarth UI Builder tasks.

## Framework Lifecycle

Qarth panels usually live under `namespace GameWish.Game` and inherit from `Qarth.AbstractAnimPanel` for animated windows. `AbstractAnimPanel` inherits `AbstractPanel`, which inherits `AbstractPage`.

Use these lifecycle hooks:

- `OnUIInit`: one-time UI initialization after `Awake`; bind button/toggle/listener callbacks here.
- `OnOpen`: runs when the panel becomes open; register events here when needed.
- `OnPanelOpen(params object[] args)`: refresh data and open dependencies here. Many panels call `OpenDependPanel(EngineUI.MaskPanel, -1)` or push analytics here.
- `OnClose`: clean lists, destroy runtime clones, clear state, and unregister work not handled by Qarth helpers.
- `OnPanelHideComplete`: call `CloseSelfPanel()` after hide animation completes.
- `OnBackKeyDown`: call `HideSelfWithAnim()` and return `BackKeyCodeResult.PROCESS_AND_BLOCK` for closable panels.

Close buttons should call `HideSelfWithAnim` or a small `OnClickClose` wrapper. Do not call `CloseSelfPanel` directly from a visible close button when the panel uses hide animation.

## Serialized Field Style

Use Unity serialized private fields with project prefixes:

```csharp
[SerializeField] private Button m_BtnClose;
[SerializeField] private Text m_TxtTitle;
[SerializeField] private Image m_ImgIcon;
[SerializeField] private GameObject m_ObjFinish;
[SerializeField] private Transform m_RootItems;
[SerializeField] private SomeItem m_ItemBase;
```

Common prefixes:

- `m_Btn...` for `Button`
- `m_Txt...` for `Text` or project `TextPic`
- `m_Img...` for `Image`
- `m_Obj...` or `m_Go...` for `GameObject`
- `m_Tog...` for `Toggle`
- `m_Sld...` for `Slider`
- `m_List...` for arrays/lists or list controllers
- `m_ItemBase` / `m_RewardInfoBase` for runtime clone templates

Keep field names stable if an existing prefab already serializes them. When renaming fields, update prefab serialized references or avoid the rename.

## Runtime Item Pattern

Repeated UI cells are usually `MonoBehaviour` classes, not panels. They often expose `SetInfo(AbstractPanel panel, conf/data)` and receive the parent panel so they can call `FindSpriteAsync`, open panels, or use panel resources.

Recommended item structure:

```csharp
public class ExampleItem : MonoBehaviour
{
    [SerializeField] private Button m_BtnClaim;
    [SerializeField] private Image m_ImgIcon;
    [SerializeField] private Text m_TxtValue;

    private SomeData m_Data;

    void OnEnable()
    {
        m_BtnClaim.onClick.AddListener(OnClickClaim);
    }

    void OnDisable()
    {
        m_BtnClaim.onClick.RemoveAllListeners();
    }

    public void SetInfo(AbstractPanel panel, SomeData data)
    {
        m_Data = data;
        panel.FindSpriteAsync(data.iconName, spr => m_ImgIcon.sprite = spr, true);
        m_TxtValue.text = data.valueText;
    }
}
```

Use null checks for optional controls. Destroy runtime clones in the parent panel `OnClose` or before rebuilding the list.

## Sprite Loading

Panels inherit `FindSprite` and `FindSpriteAsync` from `AbstractPage`.

- Use `FindSpriteAsync(spriteName, callback, true)` for Addressable/global UI sprites by name.
- Use `SetNativeSize()` only when the design expects source-size icons and it will not break layout.
- Prefer explicit `RectTransform` sizing for effect-image matching.
- If a child page/item has `m_ParentPage`, sprite lookup can fall back to parent page sprite data.

The sprite root for this project is always `Assets/ResAddressable/FolderMode/UI/Sprites`.

## Common Panel Pattern

```csharp
using Qarth;
using UnityEngine;
using UnityEngine.UI;

namespace GameWish.Game
{
    public class ExamplePanel : AbstractAnimPanel
    {
        [SerializeField] private Button m_BtnClose;

        protected override void OnUIInit()
        {
            base.OnUIInit();
            m_BtnClose.onClick.AddListener(HideSelfWithAnim);
        }

        protected override void OnPanelOpen(params object[] args)
        {
            base.OnPanelOpen(args);
            OpenDependPanel(EngineUI.MaskPanel, -1);
        }

        protected override void OnPanelHideComplete()
        {
            base.OnPanelHideComplete();
            CloseSelfPanel();
        }

        public override BackKeyCodeResult OnBackKeyDown()
        {
            HideSelfWithAnim();
            return BackKeyCodeResult.PROCESS_AND_BLOCK;
        }
    }
}
```

## Prefab Composition Rules

- Root panel prefab should preserve Qarth framework components from comparable prefabs: `RectTransform`, `Canvas`, `CanvasGroup`, `GraphicRaycaster`, `UIElement`, and the panel script when applicable.
- Keep `Canvas.overrideSorting` behavior to Qarth; do not manually fight sorting unless a comparable prefab does.
- Use `Canvas` on subtrees only when comparable prefabs use them for sorting or overdraw partitioning.
- Use project components such as `ButtonSoundCompo`, `PopButton`, `NoOverdrawImage`, `AutoTranslation`, `UIEffect`, and `TextPic` when copying or matching existing prefabs. Do not remove them casually.
- For template children, keep a single base object serialized on the panel or item and hide it at runtime in `OnUIInit` or `SetInfo`.
- Prefer preserving old object names used by scripts. Add new visual-only nodes under named roots such as `BodyBg`, `Content`, `Rewards`, `Header`, or `Board`.

## Editor Automation Pattern

For substantial prefab edits, create a temporary Editor script under `Assets/Editor`, execute a menu item through UnitySkills, save the prefab, then delete the script and `.meta`.

Use this approach to:

- Duplicate an existing prefab to `_new`.
- Instantiate or find a staging object.
- Set anchors, pivots, sizes, sprites, colors, layout groups, masks, and button targets.
- Assign serialized fields with `SerializedObject`.
- Save with `PrefabUtility.SaveAsPrefabAsset`.

Always refresh assets and check compile errors after adding or deleting Editor scripts.

## Validation Checklist

- The final prefab path is under `Assets/ResAddressable/FolderMode/UI/Prefabs`.
- Existing prefabs were not overwritten unless explicitly requested.
- New prefab uses `_new`, `_new2`, etc. when based on an existing prefab.
- All required `[SerializeField]` references are assigned.
- Runtime templates are inactive or hidden by code before cloning.
- Buttons have listeners in script and target graphics in prefab.
- Text is visible with existing project font/effects; do not change fonts unless needed.
- Unity console has no compile errors.
- Temporary Editor scripts, `.meta` files, and validation screenshots are removed.
