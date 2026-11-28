Предметы хранятся в массиве внутри контейнеров, пустая ячейка соответсвует индексу 0, нулевому количеству предметов и 


Data Table - FST_Game_Item_Asset (soft ref PDA_Game_Item)
Row Name (Index) 
	Соответсвует индексу предмета


Data Asset
FText Name;
	Наименование предмета
FText Description;
	 Описание предмета
int32 StackSize = 0;
	Максимальный базовый размер стака предмета, 0 или 1 для нестакуемых предметов
int32 Price = 0;
	Базовая цена предмета
EItemType ItemType = EItemType::None; 
	Глобальный тип предмета
EResourceType ResourceType = EResourceType::None; 
	Тип ресурса: для предметов, которые добываются добывающими профессиями
EProductType ProductType = EProductType::None;
	Тип изделия: для предметов, которые получаются резельтом перекрафта, но сами по себе не несут никакой иной функци, кроме как для дальнейшего крафта
EWeaponType WeaponType = EWeaponType::None;
	Тип оружия: тут просто, что за оружие: меч, лук и т.д.
EArmorType ArmorType = EArmorType::None;
	Тип брони: шлем, перчатки, штаны или еще что-то
EJewelryType JewelryType = EJewelryType::None;
	Тип украшения: кольцо, ожерель и т.д.
EConsumableType ConsumableType = EConsumableType::None;
	Тип расходуемого предмет: зелье или еда
TSoftClassPtr<AActor> ItemClassRef = nullptr;
	Класс актора предмет: например для оружия, может и не смысла - под вопросом
TObjectPtr<UTexture2D> ItemIcon = nullptr;
	Иконка предмета

FS_Game_Item

int32 Item_Index
	У каждого предмета свой индекс
int32 Item_Quantity
	Количество предметов. Предметы могут быть стакуемые в ячейку, а могут быть только по 1 в ячейке, в таком случае, в коде все предметы без возможности стака в пачку должны быть в количество 0, а все стакуемые от 1 до макс значения. Макс значения предмета не постоянно и отличается от места размещения. Аукцион/торговец - бесконечно, склад - х100, инвентарь - х1, от значений в Data Asset
bool IsBlocked?
	Заблокирован ли предмет для продажи или удаления
E_Item_Grade (E_Enum_Game_Item_Grade): Common


Item Info (FInstancedStruct) - Полиморфная структура с информацие о предмете

FSI_Game_Item_Equip

int32 Equip_Level
	Уровень предмета экипировки
int32 Equip_Current_Exp
	Текущий опыт на уровень
int32 Equip_Current_Durablity
	Текущая прочность предмета
int32 Equip_Maximum_Durablity
	Текущая прочность предмета

FSI_Game_Item_Gem

int32 Gem_Att_01_Progress
int32 Gem_Att_02_Progress
int32 Gem_Att_03_Progress
int32 Gem_Points_Progress

float Gem_Att_01_Value
float Gem_Att_02_Value
float Gem_Att_03_Value
float Gem_Points_Value



