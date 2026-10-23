Общая структура навыка: 
- Индекс (FName) (для каждого оружия свой диапазон от 1000-1999, 2000-2999 и т.д.)
- Имя
- Описание
- Иконка
- Anim Motage
- VFX
- Sound
- Тип оружия (Sword/Staff/Bow и т.д.)
- Уровень навыка
- Количество очков на Level Up
- Количество ударов (в anim montage)
- Количество целей 
- Тип навыка (Attack/Heal/Buff/Debaff/AoE)
- Урон навыка (в процентах от атаки (base attack + physical or magical + elemental attack - (defence цели аналогично)))
- Тип базового урона (Physical/Magical)
- Тип стихийного урона (None/Fire/Water/Cold/Lightning)
- Тип статуса (Bleed, Poison, Burn, Wet, Frozen, Electric)
- Шанс статуса (в процентах)
- Тип контроля (Stun, Weakness, Knockdown, и т.д.)
- Урон контроля по "stability" (скрытая характеристика)
- Тип Defensive Effect (Super Armor/Blocking/Invincible)
- Добавочные очки Stability на время навыка
- Расход магической энергии
- Расход выносливости
- Эффект навыка (бафф/дебафф)
- Длительность навыка (баффов/дебаффов)
- Время перезарядки
- Радиус действия
- Комбинация клавиш
- Блокировка (активируется ли навык при нажатии клавиш)
- Ability
- Learned/Owned


Data Asset (в ассете храняться неизменные и общие данные навыка )
- Index
- Name
- Description
- Description Condition Use
- Icon
- Montage
- VFX
- Sound
- Morhpling Damage Type (bool - может ли изменять/добавлять элементальный тип урона )
- Ability Class
- Cooldown Effect Class
- E_Skill_Weapon_Type (Sword, Bow etc.)
- E_Skill_Type (Attack/Heal/Buff/Debaff/AoE)
- E_Skill_Base_Damage_Type (Physical/Magical)
- E_Skill_Elemental_Damage_Type (None/Fire/Water/Cold/Lightning)
- E_Skill_Status_Type (None, Bleed, Poison, Burn, Wet, Frozen, Electric)
- E_Skill_Crowd_Control_Type (None, Stun, Weakness, Knockdown, и т.д.)
- E_Skill_Tracing_Type (None, Line, Sphere, AoE etc.)
- E_Skill_Defensive_Effect_Type (None, Super Armor/Blocking/Invincible)


Data Table (в таблице хранятся данные на навык уникальные для каждого уровня навыка)
Index Skill
	Map {Level - S_Skill_Attribute}
		S_Skill_Attribute
			Damage
			Mana Cost
			Stamina Cost
			Status Chance
			Cooldown
			Duration
			Radius
			Skill Points to Level UP
			Stability Points
			Stability Damage
			Max Targets


BPC_Skill_Weapon

Array - Sword {S_Skill_Levels} Replciated
	Index Skill (name)
	Level (int)
	Learned (bool)
	Cooldown (float)


Map - Client_Sword_Bind
	Key (E_Key) - Index

Map - Client_Sword_Block
	Key (E_Key) - Block (Boolean)


Иные переменные:
- Weapon Level  Mastery
- Weapon Exp Current  Mastery
- Weapon Exp Needed  Mastery
- Weapon Damage Multiply
- Combat Skill Points (CSP)


Примечание: 
- Определить абсолютный максимальный уровень у навыков
- Определить абсолютный максимум целей для массовых навыков
- Стоит ли делать Combat Skill Point общими для всех оружий иди отдельно для каждого из них сделав Weapon Skill Points