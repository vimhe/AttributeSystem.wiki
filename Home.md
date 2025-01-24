# Welcome to the AttributeSystem wiki!
  
# How to  run example project .

## UE5.4-5.5

1. Buy plugins " Attribute System based on DataTable", and download it  
Place the plugin in the project pulgins directory

## ue4.27-5.3

add Axis mapping

![image](https://github.com/user-attachments/assets/11913b03-3430-41da-8d84-2f57a5d2d1c2)

2. Open example map, and run

![image](https://github.com/user-attachments/assets/54d67da3-1417-4730-924e-329c942f97a4)

# How to create, read and apply one attribute data, like MaxMoveSpeed

1. Edit ZActAttributeSet.h, add Code

`	UPROPERTY(BlueprintReadOnly, Category = "MaxMoveSpeed")
	FGameplayAttributeData MaxMoveSpeed;
	ATTRIBUTE_ACCESSORS_PUSH_MODEL(UZActAttributeSet, MaxMoveSpeed)`

2. Edit UPrefabDataComponent, add Code

`UPROPERTY(EditAnywhere, BlueprintReadWrite,Category = PrefabData)
	int MaxMoveSpeed = 10;`

3. Edit AttributeConfig.h , add Code

`	UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = RoleData)
	float MaxMoveSpeed;`

4. Edit CharacterDataComponent.cpp, add Code

`ActAttribute->SetMaxMoveSpeed(AttributeConfig.MaxMoveSpeed);`

`ActAttribute->SetMaxMoveSpeed(ActCharacter->PrefabDataComponent->MaxMoveSpeed);`

5. Apply Attribute MaxMoveSpeed to character 

`ActCharacter->GetCharacterMovement()->MaxWalkSpeed = ActCharacter->GetActAttribute()->GetMaxMoveSpeed();`

6. Compile completed

Find BP_Player, Find PrefabDataComponent, 
If RoleAttrID can find data in DT_AttributeConfig, set the value in the table, otherwise set it to the value in prefabdatacomponent.

Modify MaxWalkSpeed in DT_AttributeConfig or PrefabDataComponent, Your character will gain a new maximum movement speed attribute value

7. Blueprint get attribute, For example, MaxHealth 

![image](https://github.com/user-attachments/assets/f1998583-8219-4698-86d5-81008d352acb)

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

