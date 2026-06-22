# Outfitter — ArkInventory "script ran too long" Fix

Patch for **Outfitter 12.0.0.4** (and likely later versions) that fixes a
CPU timeout crash triggered when ArkInventory + ArkInventoryRules scan your
bags while the `outfit()` category rule is active.

---

## The Error

```
Interface/AddOns/ArkInventory/Core/ArkInventoryUtil.lua:17: ERROR>
Interface/AddOns/Outfitter/OutfitterInventory.lua:183: script ran too long
```

---

## Root Cause

When ArkInventory refreshes your bag display it evaluates category rules for
every item in your bags. Any rule using `outfit()` calls into Outfitter for
each slot. The call chain looked like this:

```
ArkInventory scans item N
  → boolean_outfit_outfitter()
      → Outfitter:GetOutfitsUsingItem()
          → for each outfit M: OutfitUsesItem()
              → Outfitter:GetInventoryCache()   ← called once per outfit
                  → Synchronize()              ← rescans ALL bags
                      → GetBagItemInfo() per slot
                          → C_Item.GetItemInfo()
                              → fires GET_ITEM_INFO_RECEIVED
                                  → Flush()    ← resets NeedsUpdate = true
```

`GET_ITEM_INFO_RECEIVED` triggers `InventoryCache:Flush()`, which sets
`NeedsUpdate = true`. This means the next call to `GetInventoryCache()`
inside the outfit loop triggers a **full bag rescan**, which fires more
`GET_ITEM_INFO_RECEIVED` events. The result is roughly **O(items × outfits
× items)** work per frame — easily thousands of full bag rescans — blowing
through WoW's per-frame CPU limit.

---

## The Fix

`GetInventoryCache()` was being called once **per outfit per bag item**.
It only needs to be called **once per item lookup**.

Two files are changed:

### `Outfitter.lua` — `GetOutfitsUsingItem`

Fetch the inventory cache a single time before the outfit loop, then pass it
down to each `OutfitUsesItem` call.

```diff
 function Outfitter:GetOutfitsUsingItem(pItemInfo)
 	local vFoundOutfits
+	local vInventoryCache = self:GetInventoryCache()

 	for vCategoryID, vOutfits in pairs(self.Settings.Outfits) do
 		for _, vOutfit in ipairs(vOutfits) do
-			if vOutfit:OutfitUsesItem(pItemInfo) then
+			if vOutfit:OutfitUsesItem(pItemInfo, vInventoryCache) then
```

### `OutfitterOutfits.lua` — `_OutfitMethods:OutfitUsesItem` and `_OutfitMethodsEM:OutfitUsesItem`

Accept the pre-fetched cache as an optional second parameter. Falls back to
`GetInventoryCache()` when called without one, so any other callers are
unaffected.

```diff
-function Outfitter._OutfitMethods:OutfitUsesItem(pItemInfo)
-	if not pItemInfo then return false end
-	local vInventoryCache = Outfitter:GetInventoryCache()
+function Outfitter._OutfitMethods:OutfitUsesItem(pItemInfo, pInventoryCache)
+	if not pItemInfo then return false end
+	local vInventoryCache = pInventoryCache or Outfitter:GetInventoryCache()
```

```diff
-function Outfitter._OutfitMethodsEM:OutfitUsesItem(pItemInfo)
-	local vInventoryCache = Outfitter:GetInventoryCache()
+function Outfitter._OutfitMethodsEM:OutfitUsesItem(pItemInfo, pInventoryCache)
+	local vInventoryCache = pInventoryCache or Outfitter:GetInventoryCache()
```

---

## Installation

Copy the two patched files into your Outfitter addon folder, replacing the
originals:

```
World of Warcraft/
  _retail_/
    Interface/
      AddOns/
        Outfitter/
          Outfitter.lua          ← replace this
          OutfitterOutfits.lua   ← replace this
```

Reload your UI (`/reload`) and the error should be gone.

---

## Affected Versions

Confirmed against **Outfitter 12.0.0.4** (Interface 120001 / 120005).
The bug is present in any version where `OutfitUsesItem` calls
`GetInventoryCache()` unconditionally.

---

## Upstream

Please consider reporting this to the addon author so it can be fixed in a
future release:

- CurseForge: https://www.curseforge.com/wow/addons/outfitter
- Author: John Stephen
