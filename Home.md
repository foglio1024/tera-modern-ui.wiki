This repository will contain modded TERA `gpk` files related to main ingame windows with a new modern style, similar to the UI revamp which came with patch 75. These files will be subject to updates for tweaks and adjustments.

## Troubleshooting and FAQs
- **My skill bar is gone! What do?**
  - **[READ.](https://github.com/Foglio1024/tera-modern-ui/wiki/Home#skill-window)**
  - **[THE.](https://github.com/Foglio1024/tera-modern-ui/wiki/Home#skill-window)**
  - **[WIKI.](https://github.com/Foglio1024/tera-modern-ui/wiki/Home#skill-window)**

- **I installed the mods using TERA Toolbox but I don't see any changes.**
  - There are some incompatibility issues with some other client mods. The most reported one is **fps-pack**.

- **"ERROR: Trying to install two different GPK files with the same name: .../S1UI_PaperDoll.gpk" when installing `Modern UI: Profile`**
  - There are two versions of the `Profile` mod: "vanilla" one (reskin only) and one which shows dungeon clears amount when inspecting other players. Make sure that you're installing **only one** of them

- **I installed the mods, but the windows appear blurry.**
  - You're probably using a modded `S1Engine.ini` which is interfering with windows rendering. Open this file and make sure these values are set as follows (thanks Xtortion):
   ```ini
   LIGHT_TEXTUREGROUP_UI=(MinLODSize=1,MaxLODSize=4096,LODBias=0,MinMagFilter=aniso,MipFilter=point)
   TEXTUREGROUP_UI=(MinLODSize=1,MaxLODSize=4096,LODBias=0)
   ```
## Installation
### Automated installation
- These mods are now supported by [TERA Toolbox](https://github.com/tera-toolbox/tera-toolbox#tera-toolbox) as "client mods" (you can find them in the `Get More Mods` tab). This method of installing them will take care about dependencies and will provide automatic updates whenever there are changes and fixes to the packages.

### Manual installation

- Go to `TERA/Client/S1Game/CookedPC` and create a `_restyle` folder (or any name, as long as it has `_` as prefix). If you're already using other mods or TCC gpks for UI removal, you can use that same folder (usually `_S1UI`).
- Download the gpks you want and drop them in there.

## Screenshots and downloads
### Inventory

![img](https://cdn.discordapp.com/attachments/508588652243451937/508589384677851137/unknown.png)

- **Download: [Modern_InventoryWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_InventoryWindow)**
---

### Bank
![img](https://cdn.discordapp.com/attachments/508588652243451937/508597700627922954/unknown.png)
![img](https://cdn.discordapp.com/attachments/508588652243451937/508598672250896385/unknown.png)
![img](https://cdn.discordapp.com/attachments/508588652243451937/508597995277778954/unknown.png)

**Download: [Modern_WareHouseWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_WareHouseWindow)**

---
### Crafting popup

![img](https://cdn.discordapp.com/attachments/508588652243451937/508590139019231232/unknown.png)

**Download: [Modern_ProductionCreatePopUp](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_ProductionCreatePopUp)**

---
### Crafting window

**Download: [Modern_ProductionList](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_ProductionList)**

---

### Merchant

![img](https://media.discordapp.net/attachments/508588652243451937/573508325388320810/unknown.png)

**Download: [Modern_StoreWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_StoreWindow)**

---

### Popups

![](https://cdn.discordapp.com/attachments/508588652243451937/508742868320387085/unknown.png)

![](https://cdn.discordapp.com/attachments/508588652243451937/508720592078241820/unknown.png)

![](https://cdn.discordapp.com/attachments/508588652243451937/508719676071739412/unknown.png)

![](https://cdn.discordapp.com/attachments/508588652243451937/508719838802477086/unknown.png)

![](https://cdn.discordapp.com/attachments/508588652243451937/508733636368007201/unknown.png)

![](https://cdn.discordapp.com/attachments/508588652243451937/535911686331170816/unknown.png)


Most of popups are already included in **[Modern_Resources](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_Resources)**, while some others are inside
**[Modern_InteractionPopup](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_InteractionPopup)**.

---

### Trade broker (wip)

![](https://cdn.discordapp.com/attachments/508588652243451937/508760533734916106/unknown.png)

Already included in **[Modern_Resources](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_Resources)**, as only the background was changed for now.

---

### Guild window (wip)

![](https://cdn.discordapp.com/attachments/508588652243451937/509118578671484938/unknown.png)

**Download: [Modern_GuildWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_GuildWindow)**

---

### Profile window

![](https://cdn.discordapp.com/attachments/508588652243451937/510752661604270101/unknown.png)
![](https://cdn.discordapp.com/attachments/508588652243451937/510758099544702976/unknown.png)
![](https://cdn.discordapp.com/attachments/508588652243451937/510780402919669770/unknown.png)

**Download: [Modern_PaperDoll](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_PaperDoll)**

**Download with visible clears by Risenio: [Modern_PaperDoll_Clears](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_PaperDoll_Clears)**

**Note:** version with visible clears will stop working with patch 82.

---

### Friend list

![](https://cdn.discordapp.com/attachments/508588652243451937/510861915178663937/unknown.png)

**Download: [Modern_CommunityWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_CommunityWindow)**

---

### Skill window

This window will come in **restyled** and **modded** versions.
- **Restyled** version will only feature new design.
- **Modded** version will feature new design and **automatic hiding of skill bar, like showed in [this video](https://www.youtube.com/watch?v=XspIwbhY5LI)**

Restyle is not available yet.

**Download: [Modern_SkillWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_SkillWindow)**

---

### Talents window

![](https://cdn.discordapp.com/attachments/508588652243451937/513062916174512128/unknown.png)
![](https://cdn.discordapp.com/attachments/508588652243451937/513062710221602826/unknown.png)

**Download: [Modern_EpWindow](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_EpWindow)**

---

### Compass

![](https://cdn.discordapp.com/attachments/508588652243451937/513061961253126144/unknown.png)
![](https://cdn.discordapp.com/attachments/508588652243451937/513061915875082256/unknown.png)

**Download: [Modern_MiniMap](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_MiniMap)**

---

### Parcel post

![](https://cdn.discordapp.com/attachments/508588652243451937/525377566144593961/unknown.png)

**Download: [Modern_ParcelPostLog](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_ParcelPostLog)**

---

### Equipment Infusion

![](https://media.discordapp.net/attachments/508588652243451937/564529384552267786/unknown.png)

**Download: [Modern_EquipmentCombine](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_EquipmentCombine)**

---

### Forge

![](https://cdn.discordapp.com/attachments/508588652243451937/564539044122460160/unknown.png)

**Download: [Modern_EquipmentUpgrade](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_EquipmentUpgrade)**

---

### Resources

Resource files containing textures used by pretty much all windows. This includes button backgrounds, map icons, scroll bars, etc. These packages are automatically downloaded as dependencies if other Modern UI windows are installed via TERA Toolbox.

**Download: [Modern_Resources](https://github.com/Foglio1024/tera-modern-ui/tree/master/Modern_Resources)**
