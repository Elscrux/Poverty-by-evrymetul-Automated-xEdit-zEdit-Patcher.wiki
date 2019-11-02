On every layer of conditions there has to be at least one that is true.

## References
### Rules for a record to be processed:
**Record will be processed**
* processREFR is activated
	* Poverty is not the winning override
		* The signature of the base record is 'ALCH', 'AMMO', 'ARMO', 'BOOK', 'INGR', 'MISC', 'SLGM' or 'WEAP'
			* The record doesn't have the flag 'Initially Disabled' activated
				* The EditorID of the record is not on blacklistREFR
				* The EditorID of the record is on whitelistREFR
				* The EditorID of the record is on blacklistREFR and on whitelistREFR
					* The EditorID of the base record is not on blacklist
					* The EditorID of the base record is on whitelist
					* The EditorID of the base record is on blacklist and on whitelist

### Rules in the processing:

**Base record is set to DummyDrink:**
  * The signature of the base record is 'ALCH'
    * The base record has the keyword 'VendorItemPotion' or 'VendorItemPoison'
    * The base record has 'ENIT/Sound - Consume' and its value isn't 'NULL' and it has the FormID '000B6435'

**Base record is set to DummyFood:**
  * The signature of the base record is 'ALCH'
    * The base record would not be set to DummyDrink

**Base record is set to DummyArrow:**
  * The signature of the base record is 'AMMO'

**Base record is set to DummyBoots:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ArmorBoots'
    * The base record has the keyword 'ClothingFeet'

**Base record is set to DummyCuirass:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ArmorCuirass'
    * The base record has the keyword 'ClothingBody'

**Base record is set to DummyGauntlets:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ArmorGauntlets'
    * The base record has the keyword 'ClothingHands'

**Base record is set to DummyHelmet:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ArmorHelmet'
    * The base record has the keyword 'ClothingHead'

**Base record is set to DummyShield:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ArmorShield'

**Base record is set to DummyCirclet:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ClothingCirclet'

**Base record is set to DummyRing:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ClothingRing'

**Base record is set to DummyAmulet:**
  * The signature of the base record is 'ARMO'
    * The base record has the keyword 'ClothingNecklace'

**Base record is set to DummyBook:**
  * The signature of the base record is 'BOOK'

**Base record is set to DummyIngredient:**
  * The signature of the base record is 'INGR'

**Base record is set to DummySeptim:**
  * The signature of the base record is 'MISC'
    * The EditorID of the base record includes 'Gold001'

**Base record is set to DummyResource:**
  * The signature of the base record is 'MISC'
    * The base record gets referenced by a record that has the signature 'COBJ'

**Base record is set to DummySoulGem:**
  * The signature of the base record is 'SLGM'
    * The base record has the keyword 'ClothingNecklace'

**Base record is set to DummyBattleaxe:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeBattleaxe'

**Base record is set to DummyBow:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeBow'

**Base record is set to DummyDagger:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeDagger'

**Base record is set to DummyGreatSword:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeGreatsword'

**Base record is set to DummyMace:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeMace'

**Base record is set to DummySword:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeSword'

**Base record is set to DummyWarAxe:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeWarAxe'

**Base record is set to DummyWarhammer:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeWarhammer'

**Base record is set to DummyStaff:**
  * The signature of the base record is 'WEAP'
    * The base record has the keyword 'WeapTypeStaff'

## Containers
### Rules for a record to be processed:
**Record will be processed**
* processCONT is activated
* Poverty is not the winning override
	* The record has items in it
		* The EditorID of the record is not on blacklistCONT
		* The EditorID of the record is on whitelistCONT
		* The EditorID of the record is on blacklistCONT and on whitelistCONT

### Rules in the processing:
**Item is replaced by its poverty variant**
* The signature of the item is not 'KEYM' or 'LVLI'
	* The EditorID of the item is not on blacklist
	* The EditorID of the item is on whitelist
	* The EditorID of the item is on blacklist and on whitelist

## Leveled Lists
### Rules for a record to be processed:
**Record will be processed**
* processLVLI is activated
	* Poverty is not the winning override
		* The record has leveled entries in it
			* The EditorID of the record is not on blacklistLVLI
			* The EditorID of the record is on whitelistLVLI
			* The EditorID of the record is on blacklistLVLI and on whitelistLVLI
				* The record gets not referenced by a record with the signature 'OTFT'

### Rules in the processing:
**Leveled entry is replaced by its poverty _FLORA variant**
* The signature of the leveled entry is not 'KEYM' or 'LVLI' or 'WEAP'
* The signature of the leveled entry is 'WEAP' and it only gets used by record with the signature 'NPC_' or 'QUST'
* The signature of the leveled entry is 'AMMO' and the count is bigger than one
	* The EditorID of the leveled entry is not on blacklist
	* The EditorID of the leveled entry is on whitelist
	* The EditorID of the leveled entry is on blacklist and on whitelist
		* The record gets not referenced by a record with the signature 'FLOR' or 'TREE'

**Leveled entry is replaced by its poverty _NPC variant**
* The signature of the leveled entry is not 'KEYM' or 'LVLI' or 'WEAP'
* The signature of the leveled entry is 'WEAP' and it only gets used by record with the signature 'NPC_' or 'QUST'
* The signature of the leveled entry is 'AMMO' and the count is bigger than one
	* The EditorID of the leveled entry is not on blacklist
	* The EditorID of the leveled entry is on whitelist
	* The EditorID of the leveled entry is on blacklist and on whitelist
		* The signature of the leveled entry is 'AMMO' and the record gets only referenced by a record with the signature 'NPC_' or 'QUST'
			* The leveled entry would not be replaced by its poverty _FLORA variant

**Leveled entry is replaced by its poverty variant**
* The signature of the leveled entry is not 'KEYM' or 'LVLI' or 'WEAP'
* The signature of the leveled entry is 'WEAP' and it only gets used by record with the signature 'NPC_' or 'QUST'
* The signature of the leveled entry is 'AMMO' and the count is bigger than one
	* The EditorID of the leveled entry is not on blacklist
	* The EditorID of the leveled entry is on whitelist
	* The EditorID of the leveled entry is on blacklist and on whitelist
		* The leveled entry would not be replaced by its poverty _FLORA or _NPC variant

## NPCs
### Rules for a record to be processed:
**Record will be processed**
* processNPC_ is activated
	* Poverty is not the winning override
		* The record has items in it
			* The EditorID of the record is not on blacklistNPC
			* The EditorID of the record is on whitelistNPC
			* The EditorID of the record is on blacklistNPC and on whitelistNPC

### Rules in the processing:
**Item is replaced by its poverty variant**
* The signature of the item is not 'AMMO' or 'ARMO' or 'KEYM' or 'LVLI' or 'WEAP'
* The signature of the item is 'AMMO' or 'ARMO' and the count is bigger than one
	* The EditorID of the item is not on blacklist
	* The EditorID of the item is on whitelist
	* The EditorID of the item is on blacklist and on whitelist

## Flora
### Rules for a record to be processed:
**Record will be processed**
* processFLOR is activated
	* Poverty is not the winning override
		* The record has an ingredient in it
			* The signature of the ingredient is 'ALCH' or 'AMMO' or 'ARMO' or 'BOOK' or 'INGR' or 'MISC' oor 'SLGM' or 'WEAP'
				* The EditorID of the record is not on blacklistFLOR
				* The EditorID of the record is on whitelistFLOR
				* The EditorID of the record is on blacklistFLOR and on whitelistFLOR

### Rules in the processing:

## Trees
### Rules for a record to be processed:
**Record will be processed**
* processTREE is activated
	* Poverty is not the winning override
		* The record has an ingredient in it
			* The signature of the ingredient is 'ALCH' or 'AMMO' or 'ARMO' or 'BOOK' or 'INGR' or 'MISC' oor 'SLGM' or 'WEAP'
				* The EditorID of the record is not on blacklistTREE
				* The EditorID of the record is on whitelistTREE
				* The EditorID of the record is on blacklistTREE and on whitelistTREE

### Rules in the processing:
