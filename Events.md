# 简体中文

简体中文 | [English](https://github.com/mrqx0195/mrqx-s-Slashblade-Core/wiki/Events#english)

所有方法均省略了继承自父类的通用逻辑，仅保留子类特有的公开方法。

~~（由DeepSeek-r1书写，我实在懒得写了）~~

建议配合具体代码阅读。

---
### BladeChangeSpecialEffectEvent

当拔刀剑在刀挂台上改变SE时触发

#### public ResourceLocation getSEKey()
- 返回：当前特殊效果的资源标识

#### public ResourceLocation setSEKey(ResourceLocation SEKey)
设置新的特殊效果资源标识
- 参数：SEKey - 新资源标识
- 返回：设置后的资源标识

#### public int getShrinkCount()
获取物品消耗数量
- 返回：消耗值

#### public int setShrinkCount(int shrinkCount)
设置物品消耗数量
- 参数：shrinkCount - 新消耗值
- 返回：设置后的消耗值

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### BladeChangeSpecialAttackEvent

当拔刀剑在刀挂台上改变SA时触发

#### public ResourceLocation getSAKey()
- 返回：当前特殊攻击的资源标识

#### public ResourceLocation setSAKey(ResourceLocation SAKey)
设置新的特殊攻击资源标识
- 参数：SAKey - 新资源标识
- 返回：设置后的资源标识

#### public int getShrinkCount()
获取物品消耗数量
- 返回：消耗值

#### public int setShrinkCount(int shrinkCount)
设置物品消耗数量
- 参数：shrinkCount - 新消耗值
- 返回：设置后的消耗值

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### PreCopySpecialEffectFromBladeEvent

当拔刀剑在刀挂台上复制SE时，在复制操作正式执行之前触发。

#### public ResourceLocation getSEKey()
- 返回：要复制的特殊效果标识

#### public ResourceLocation setSEKey(ResourceLocation SEKey)
修改要复制的特殊效果标识
- 参数：SEKey - 新资源标识
- 返回：设置后的资源标识

#### public int getShrinkCount()
获取复制操作消耗数量
- 返回：消耗值

#### public int setShrinkCount(int shrinkCount)
设置复制操作消耗数量
- 参数：shrinkCount - 新消耗值
- 返回：设置后的消耗值

#### public boolean isRemovable()
检查效果是否可移除
- 返回：可移除状态

#### public boolean setRemovable(boolean isRemovable)
设置效果可移除状态
- 参数：isRemovable - 新状态
- 返回：设置后的状态

#### public boolean isCopiable()
检查效果是否可复制
- 返回：可复制状态

#### public boolean setCopiable(boolean isCopiable)
设置效果可复制状态
- 参数：isCopiable - 新状态
- 返回：设置后的状态

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### CopySpecialEffectFromBladeEvent

当拔刀剑在刀挂台上复制SE时，在复制操作正式执行之后触发。

#### public ResourceLocation getSEKey()
- 返回：已复制的特殊效果标识

#### public boolean isRemovable()
获取效果可移除状态
- 返回：可移除状态

#### public boolean isCopiable()
获取效果可复制状态
- 返回：可复制状态

#### public ItemStack getOrb()
获取生成的效果存储物品
- 返回：物品堆栈

#### public ItemEntity getItemEntity()
获取生成的物品实体对象
- 返回：物品实体

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### PreCopySpecialAttackFromBladeEvent

当拔刀剑在刀挂台上复制SA时，在复制操作正式执行之前触发。

#### public ResourceLocation getSAKey()
- 返回：要复制的特殊攻击标识

#### public ResourceLocation setSAKey(ResourceLocation SAKey)
修改要复制的特殊攻击标识
- 参数：SAKey - 新资源标识
- 返回：设置后的资源标识

#### public int getShrinkCount()
获取复制操作消耗数量
- 返回：消耗值

#### public int setShrinkCount(int shrinkCount)
设置复制操作消耗数量
- 参数：shrinkCount - 新消耗值
- 返回：设置后的消耗值

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### CopySpecialAttackFromBladeEvent

当拔刀剑在刀挂台上复制SA时，在复制操作正式执行之后触发。

#### public ResourceLocation getSAKey()
- 返回：已复制的特殊攻击标识

#### public ItemStack getOrb()
获取生成的效果存储物品
- 返回：物品堆栈

#### public ItemEntity getItemEntity()
获取生成的物品实体对象
- 返回：物品实体

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### ProudSoulEnchantmentEvent

当拔刀剑在刀挂台上附魔时触发。

#### public Enchantment getEnchantment()
- 返回：目标附魔类型

#### public Enchantment setEnchantment(Enchantment enchantment)
修改目标附魔类型
- 参数：enchantment - 新附魔类型
- 返回：设置后的附魔类型

#### public int getEnchantLevel()
获取附魔等级
- 返回：附魔等级

#### public int setEnchantLevel(int enchantLevel)
设置附魔等级
- 参数：enchantLevel - 新等级
- 返回：设置后的等级

#### public boolean willTryNextEnchant()
检查是否继续尝试其他附魔

#### public boolean setWillTryNextEnchant(boolean tryNextEnchant)
设置是否继续尝试其他附魔
- 参数：tryNextEnchant - 新状态
- 返回：设置后的状态

#### public int getTotalShrinkCount()
获取总消耗数量
- 返回：消耗值

#### public int setTotalShrinkCount(int totalShrinkCount)
设置总消耗数量
- 参数：totalShrinkCount - 新消耗值
- 返回：设置后的消耗值

#### public float getProbability()
获取附魔成功率
- 返回：成功概率

#### public float setProbability(float probability)
设置附魔成功率
- 参数：probability - 新概率值
- 返回：设置后的概率值

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
获取原始攻击事件对象
- 返回：原始攻击事件

---
### RefineProgressEvent

当拔刀剑在铁砧上进行精炼时，在精炼过程中触发。

#### public int getMaterialCost()
获取当前材料消耗
- 返回：当前材料消耗

#### public int setMaterialCost(int materialCost)
设置材料消耗
- 参数：materialCost - 新消耗值
- 返回：设置后的消耗值

#### public int getLevelCost()
获取当前经验等级消耗
- 返回：当前经验等级消耗

#### public int setLevelCost(int levelCost)
设置经验等级消耗
- 参数：levelCost - 新消耗值
- 返回：设置后的消耗值

#### public int getCostResult()
获取当前经验消耗结果
- 返回：当前经验消耗结果

#### public int getRefineResult()
获取当前精炼结果
- 返回：当前精炼结果

#### public int setRefineResult(int refineResult)
设置精炼结果数值
- 参数：refineResult - 新结果值
- 返回：设置后的结果值

#### public AnvilUpdateEvent getOriginalEvent()
获取原始铁砧事件对象
- 返回：原始铁砧事件

---
### RefineSettlementEvent

当拔刀剑在铁砧上进行精炼时，在精炼结算时触发。

#### public int getMaterialCost()
获取最终材料消耗
- 返回：最终材料消耗

#### public int setMaterialCost(int materialCost)
修改最终材料消耗
- 参数：materialCost - 新消耗值
- 返回：设置后的消耗值

#### public int getCostResult()
获取最终经验消耗
- 返回：设置后的消耗值

#### public int setCostResult(int costResult)
修改最终经验消耗
- 参数：costResult - 新消耗值
- 返回：设置后的消耗值

#### public int getRefineResult()
获取最终精炼结果
- 返回：设最终精炼结果

#### public int setRefineResult(int refineResult)
修改最终精炼结果
- 参数：refineResult - 新结果值
- 返回：设置后的结果值

#### public AnvilUpdateEvent getOriginalEvent()
获取原始铁砧事件对象

# English

[简体中文](https://github.com/mrqx0195/mrqx-s-Slashblade-Core/wiki/Events#简体中文) | English

All methods omit common logic inherited from parent classes, focusing only on subclass-specific public methods.

~~(Translated by DeepSeek-r1; I'm just too lazy to do it myself)~~

(In case of any discrepancies, the Simplified Chinese (简体中文) version shall take precedence.)

Recommended to read alongside the actual code implementation.

---
### BladeChangeSpecialEffectEvent

#### public ResourceLocation getSEKey()
- Returns: Current special effect's resource identifier

#### public ResourceLocation setSEKey(ResourceLocation SEKey)
Sets new special effect resource identifier
- Param: SEKey - New resource identifier
- Returns: Set resource identifier

#### public int getShrinkCount()
Gets item consumption count
- Returns: Consumption value

#### public int setShrinkCount(int shrinkCount)
Sets item consumption count
- Param: shrinkCount - New consumption value
- Returns: Set consumption value

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### BladeChangeSpecialAttackEvent

#### public ResourceLocation getSAKey()
- Returns: Current special attack's resource identifier

#### public ResourceLocation setSAKey(ResourceLocation SAKey)
Sets new special attack resource identifier
- Param: SAKey - New resource identifier
- Returns: Set resource identifier

#### public int getShrinkCount()
Gets item consumption count
- Returns: Consumption value

#### public int setShrinkCount(int shrinkCount)
Sets item consumption count
- Param: shrinkCount - New consumption value
- Returns: Set consumption value

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### PreCopySpecialEffectFromBladeEvent

#### public ResourceLocation getSEKey()
- Returns: Special effect identifier to copy

#### public ResourceLocation setSEKey(ResourceLocation SEKey)
Modifies special effect identifier to copy
- Param: SEKey - New resource identifier
- Returns: Set resource identifier

#### public int getShrinkCount()
Gets copy operation consumption count
- Returns: Consumption value

#### public int setShrinkCount(int shrinkCount)
Sets copy operation consumption count
- Param: shrinkCount - New consumption value
- Returns: Set consumption value

#### public boolean isRemovable()
Checks if effect is removable
- Returns: Removable status

#### public boolean setRemovable(boolean isRemovable)
Sets effect removable status
- Param: isRemovable - New status
- Returns: Set status

#### public boolean isCopiable()
Checks if effect is copiable
- Returns: Copiable status

#### public boolean setCopiable(boolean isCopiable)
Sets effect copiable status
- Param: isCopiable - New status
- Returns: Set status

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### CopySpecialEffectFromBladeEvent

#### public ResourceLocation getSEKey()
- Returns: Copied special effect identifier

#### public boolean isRemovable()
Gets effect removable status
- Returns: Removable status

#### public boolean isCopiable()
Gets effect copiable status
- Returns: Copiable status

#### public ItemStack getOrb()
Gets generated effect storage item
- Returns: ItemStack

#### public ItemEntity getItemEntity()
Gets generated item entity object
- Returns: Item entity

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### PreCopySpecialAttackFromBladeEvent

#### public ResourceLocation getSAKey()
- Returns: Special attack identifier to copy

#### public ResourceLocation setSAKey(ResourceLocation SAKey)
Modifies special attack identifier to copy
- Param: SAKey - New resource identifier
- Returns: Set resource identifier

#### public int getShrinkCount()
Gets copy operation consumption count
- Returns: Consumption value

#### public int setShrinkCount(int shrinkCount)
Sets copy operation consumption count
- Param: shrinkCount - New consumption value
- Returns: Set consumption value

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### CopySpecialAttackFromBladeEvent

#### public ResourceLocation getSAKey()
- Returns: Copied special attack identifier

#### public ItemStack getOrb()
Gets generated attack storage item
- Returns: ItemStack

#### public ItemEntity getItemEntity()
Gets generated item entity object
- Returns: Item entity

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### ProudSoulEnchantmentEvent

#### public Enchantment getEnchantment()
- Returns: Target enchantment type

#### public Enchantment setEnchantment(Enchantment enchantment)
Modifies target enchantment type
- Param: enchantment - New enchantment type
- Returns: Set enchantment type

#### public int getEnchantLevel()
Gets enchantment level
- Returns: Enchantment level

#### public int setEnchantLevel(int enchantLevel)
Sets enchantment level
- Param: enchantLevel - New level
- Returns: Set level

#### public boolean willTryNextEnchant()
Checks if should attempt other enchantments

#### public boolean setWillTryNextEnchant(boolean tryNextEnchant)
Sets whether to attempt other enchantments
- Param: tryNextEnchant - New status
- Returns: Set status

#### public int getTotalShrinkCount()
Gets total consumption count
- Returns: Consumption value

#### public int setTotalShrinkCount(int totalShrinkCount)
Sets total consumption count
- Param: totalShrinkCount - New consumption value
- Returns: Set consumption value

#### public float getProbability()
Gets enchantment success probability
- Returns: Success probability

#### public float setProbability(float probability)
Sets enchantment success probability
- Param: probability - New probability value
- Returns: Set probability value

#### public SlashBladeEvent.BladeStandAttackEvent getOriginalEvent()
Gets original attack event object
- Returns: Original attack event

---
### RefineProgressEvent

#### public int getMaterialCost()
Gets current material cost
- Returns: Current material cost

#### public int setMaterialCost(int materialCost)
Sets material cost
- Param: materialCost - New cost value
- Returns: Set cost value

#### public int getLevelCost()
Gets current experience level cost
- Returns: Current level cost

#### public int setLevelCost(int levelCost)
Sets experience level cost
- Param: levelCost - New cost value
- Returns: Set cost value

#### public int getCostResult()
Gets current experience cost result
- Returns: Current experience cost result

#### public int getRefineResult()
Gets current refine result
- Returns: Current refine result

#### public int setRefineResult(int refineResult)
Sets refine result value
- Param: refineResult - New result value
- Returns: Set result value

#### public AnvilUpdateEvent getOriginalEvent()
Gets original anvil event object
- Returns: Original anvil event

---
### RefineSettlementEvent

#### public int getMaterialCost()
Gets final material cost
- Returns: Final material cost

#### public int setMaterialCost(int materialCost)
Modifies final material cost
- Param: materialCost - New cost value
- Returns: Set cost value

#### public int getCostResult()
Gets final experience cost
- Returns: Final experience cost

#### public int setCostResult(int costResult)
Modifies final experience cost
- Param: costResult - New cost value
- Returns: Set cost value

#### public int getRefineResult()
Gets final refine result
- Returns: Final refine result

#### public int setRefineResult(int refineResult)
Modifies final refine result
- Param: refineResult - New result value
- Returns: Set result value

#### public AnvilUpdateEvent getOriginalEvent()
Gets original anvil event object
- Returns: Original anvil event