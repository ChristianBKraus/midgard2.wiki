# Routes

**GET** /character  
Returns all characters. 

**GET** /character/{name}  
Returns character by name. 

**POST** /character (Body: PlayerCharacter)  
Creates a new character. 

**PATCH** /character/learn (Body: Learn)  
Lets a character learn a skill or improve the bonus of a skill. 

**PATCH** /character/grant (Body: Grant)  
Grants the reward of a mastered adventure. 

**PATCH** /character/levelup (Body: LevelUp)  
Levels up a character. 


# Required body objects

## PlayerCharacter

@Id String name  
String className  
int level  
String race

int spentEp  
int notSpentEp  
int totalEp  
int gold

int st, gs, gw, ko, in, zt, au, pa  
int stBonus, gsBonus ...

int lp  
int apRoll  
int ap

## Skill

String name  
int level  
String baseAttribute  
int attributeBonus  
int bonus  
int practice  
int costGold  
int costEp  
boolean learned

## Learn
String name  
String skill  
int gold  

## Grant
String name  
int ep  
int gold  

## LevelUp
String name  
int apRoll  
String attribute  
int increment