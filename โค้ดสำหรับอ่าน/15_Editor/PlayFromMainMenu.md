# PlayFromMainMenu.cs

**หมวด:** [Editor — เครื่องมือใน Unity Editor](README.md)  
**ไฟล์จริง:** [`Assets/Editor/PlayFromMainMenu.cs`](../../Assets/Editor/PlayFromMainMenu.cs)  
**จำนวนบรรทัด:** 27

## หน้าที่
กด Play แล้วเริ่มจากฉาก MainMenu เสมอ

## ฟังก์ชันในไฟล์

| บรรทัด | ฟังก์ชัน | คำอธิบาย (จากคอมเมนต์ในโค้ด) |
|---|---|---|
| 14 | `Apply()` | - |
| 22 | `Toggle()` | - |

## โค้ดเต็ม

```csharp
using UnityEditor;
using UnityEditor.SceneManagement;

// กด Play ที่ฉากไหนก็เริ่มจากหน้า MainMenu (ปิดได้ที่ Tools > Slime Eater)
[InitializeOnLoad]
public static class PlayFromMainMenu
{
    const string Key = "SlimeEater.PlayFromMenu";
    const string MenuPath = "Tools/Slime Eater/Play From Main Menu";
    const string ScenePath = "Assets/Scenes/MainMenu.unity";

    static PlayFromMainMenu() => EditorApplication.delayCall += Apply;

    static void Apply()
    {
        bool on = EditorPrefs.GetBool(Key, true);
        EditorSceneManager.playModeStartScene = on ? AssetDatabase.LoadAssetAtPath<SceneAsset>(ScenePath) : null;
        Menu.SetChecked(MenuPath, on);
    }

    [MenuItem(MenuPath, priority = 30)]
    static void Toggle()
    {
        EditorPrefs.SetBool(Key, !EditorPrefs.GetBool(Key, true));
        Apply();
    }
}
```

[← กลับหมวด](README.md) · [หน้ารวม](../README.md)
