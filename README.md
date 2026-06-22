# Outfitter — Bug Fix Patch (Interface 120007)

Patch for **Outfitter 12.0.0.4** fixing three bugs found during a code audit
against interface version 120007. One is a crash that affects every player;
one is a logic error that corrupts item identity for items with a bonus ID of
exactly zero; and one prevents WoW from loading the addon without "Load
outdated addons" enabled.

---

## Files Changed

| File | Change |
|---|---|
| `Outfitter.toc` | Added `120007` to the Interface version list |
| `OutfitterInventory.lua` | Fixed nil crash + BonusID zero-value coercion |
| `OutfitterOutfits.lua` | Cache fix (see ArkInventory section below) |
| `Outfitter.lua` | Cache fix (see ArkInventory section below) |
| `Compat.lua` | Exposed `BuildVersion`; documented IS_WOW1002 state |

---

## Bug 1 — Crash: `attempt to compare nil with number` (OutfitterInventory.lua)

**Severity:** High — crashes Outfitter for any basic item (herb, ore, gray
gear, unenchanted gear, consumables) that has no bonus IDs in its item link.

**Location:** `Outfitter._ItemInfo:GetItemInfoFromLink`, around line 355.

**Root cause:** Item links carry a variable number of colon-separated fields.
Items without bonus IDs have fewer than 13 fields, so `itemCodes[13]` is nil.
`tonumber(nil)` returns nil. The next line then does `if numBonusIDs > 0`
which Lua throws as *"attempt to compare nil with number"*.

```diff
- local numBonusIDs = tonumber(numBonusIDsString)
+ -- Guard: itemCodes[13] is nil for short item links (herbs, basic items, etc.)
+ local numBonusIDs = tonumber(numBonusIDsString) or 0
```

---

## Bug 2 — Logic: bonus ID of `0` silently becomes `""` in item identity string (OutfitterInventory.lua)

**Severity:** Medium — causes Outfitter to not recognise an item as the same
item when its bonus ID is legitimately zero, which can break outfit matching.

**Location:** Same function, the `BonusIDs` string construction line.

**Root cause:** The original code uses `bonusID1 ~= 0` to decide whether to
include the value. If the actual bonus ID stored in the link is `0`, this
evaluates to false and writes `""` instead of `"0"`, producing a different
string than a link that has no bonus IDs at all.

```diff
- self.BonusIDs = (numBonusIDsString ~= 0 and numBonusIDsString or "")
-     ..":"..(bonusID1 ~= 0 and bonusID1 or "")
-     ..":"..(bonusID2 ~= 0 and bonusID2 or "")
+ -- Use explicit nil checks so a real bonusID of 0 is preserved as "0" not ""
+ self.BonusIDs = (numBonusIDs ~= 0 and numBonusIDsString or "")
+     ..":"..(bonusID1 ~= nil and tostring(bonusID1) or "")
+     ..":"..(bonusID2 ~= nil and tostring(bonusID2) or "")
```

---

## Bug 3 — TOC: addon flagged as outdated on 120007 (Outfitter.toc)

**Severity:** Low — WoW marks the addon as outdated; it will not load for
players who have not ticked "Load out of date AddOns" on the character
select screen.

```diff
- ## Interface: 120001, 120005
+ ## Interface: 120001, 120005, 120007
```

---

## ArkInventory "script ran too long" Fix

If you use both Outfitter and ArkInventory with the `outfit()` category rule,
a separate performance bug causes a "script ran too long" crash. The fix is
also included in this patch.

**Root cause:** `GetInventoryCache()` was called once per outfit per bag item
during ArkInventory's scan. Each call could trigger a full bag rescan via
`Synchronize()`, and `C_Item.GetItemInfo()` calls inside that rescan fired
`GET_ITEM_INFO_RECEIVED` which reset `NeedsUpdate = true`, causing the next
call to rebuild from scratch. The result was O(items × outfits × items)
work per frame.

**Fix:** Fetch the inventory cache once at the top of `GetOutfitsUsingItem`
and pass it into each `OutfitUsesItem` call rather than re-fetching it for
every outfit.

`Outfitter.lua` — `GetOutfitsUsingItem`:
```diff
 function Outfitter:GetOutfitsUsingItem(pItemInfo)
 	local vFoundOutfits
+	local vInventoryCache = self:GetInventoryCache()

 	for vCategoryID, vOutfits in pairs(self.Settings.Outfits) do
 		for _, vOutfit in ipairs(vOutfits) do
-			if vOutfit:OutfitUsesItem(pItemInfo) then
+			if vOutfit:OutfitUsesItem(pItemInfo, vInventoryCache) then
```

`OutfitterOutfits.lua` — both `OutfitUsesItem` variants:
```diff
-function Outfitter._OutfitMethods:OutfitUsesItem(pItemInfo)
-	local vInventoryCache = Outfitter:GetInventoryCache()
+function Outfitter._OutfitMethods:OutfitUsesItem(pItemInfo, pInventoryCache)
+	local vInventoryCache = pInventoryCache or Outfitter:GetInventoryCache()

-function Outfitter._OutfitMethodsEM:OutfitUsesItem(pItemInfo)
-	local vInventoryCache = Outfitter:GetInventoryCache()
+function Outfitter._OutfitMethodsEM:OutfitUsesItem(pItemInfo, pInventoryCache)
+	local vInventoryCache = pInventoryCache or Outfitter:GetInventoryCache()
```

---

## Installation

Copy these files into your Outfitter addon folder, replacing the originals:

```
World of Warcraft/_retail_/Interface/AddOns/Outfitter/
  Outfitter.toc
  Outfitter.lua
  OutfitterInventory.lua
  OutfitterOutfits.lua
  Compat.lua
```

Then `/reload` in-game.

---

## Upstream

- CurseForge: https://www.curseforge.com/wow/addons/outfitter
- Author: John Stephen
- Addon version audited: 12.0.0.4
