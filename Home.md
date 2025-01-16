# Welcome to the AttributeSystem wiki!
  
# How to  run example project .

1. Buy plugins " Attribute System based on DataTable", and download it  
Place the plugin in the project pulgins directory

2. Open example map, and run

![image](https://github.com/user-attachments/assets/54d67da3-1417-4730-924e-329c942f97a4)

# How to read attribute data

Find BP_Player, Find PrefabDataComponent, 
If RoleAttrID can find data in DT_AttributeConfig, set the value in the table, otherwise set it to the value in prefabdatacomponent.

# How to create new Role Attribute

1.Open DT_AttributeConfig.

![image](https://github.com/user-attachments/assets/dfc09c5d-f34b-4ddb-aeca-61216dbce69f)

2.Add attribtue data, set Row Name

![image](https://github.com/user-attachments/assets/83f589bc-cc4c-4466-9bc2-9c9fa64b3787)

3.open bp_player. open prefab data Component,set RoleAttrID

![image](https://github.com/user-attachments/assets/ad6365de-1dc8-4f2e-aa89-963a18f990b0)

# Blueprint Description

Assets: Character Skelemesh,Animation,Material
Blueprints: PlayerCharacter, UMG, GameMode
Config:AttributeConfig,UmgConfig
Input: Input Actions
Map: Test Map

