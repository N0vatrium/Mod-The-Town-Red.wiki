Most of the properties are self explanatory, check the note for the others

# Base Ref
string Id &nbsp;&nbsp;&nbsp;// MUST BE UNIQUE ACROSS EVERY MOD, yourname.yourmod.youritem is a good idea  
string Name  
string Type &nbsp;&nbsp;&nbsp;// only weapon atm
Vector3? Scale &nbsp;&nbsp;&nbsp;// optional but highly recommanded  


# Weapon Ref
string Model  
string HoldType &nbsp;&nbsp;&nbsp;// "one", "two_thin", "two_thick"   
Vector3 HandHold  
Vector3 HandHoldRight
Vector3 HandHoldTwoHandRight    
Vector3 HandHoldEnemy  
Vector3 HandHoldEnemyRight  
Vector3 HandHoldEnemyLeft  
Quaternion HandHoldNonCombatLocalRotationInverse  
Quaternion HandHoldNonCombatRightLocalRotationInverse  
Quaternion HandHoldRightTwoLocalRotationInverse  
Quaternion UseHandHoldLocalRotationInverse  
Quaternion HandHoldEnemyLocalRotationInverse  
Quaternion HandHoldEnemyRightLocalRotationInverse  
bool AttemptToFixStabPosition &nbsp;&nbsp;&nbsp;// idk what it does lol, some weapons have it some don't  
float BreakChanceOnBlock  
float BreakChanceOnBlockFullHealth  
float BreakChanceOnHitIntoEnvMax  
float BreakChanceOnHitIntoEnvMin  
float BreakChanceOnHitIntoEnvVelocityMod  
float BreakChanceOnSwing  
float BreakChanceOnSwingFullHealth  
float BreakChanceOnThrow  
float BreakChanceOnThrowFullHealth  
float BreakChanceOnThrust  
float BreakChanceOnThrustFullHealth  
float BreakChanceWhenHitFromOtherWeaponByDamageMod  
float BreakChanceWhenHitFromOtherWeaponMax  
float BreakChanceWhenHitFromOtherWeaponMin  
float BreakChanceWhenShotMax  
float BreakChanceWhenShotMin  
bool BreakOnAttack  
bool BreakWhenShot  
bool CanBePickedUpByEnemies  
bool CanBreakOnHitFromWeapon  
bool CanDamage &nbsp;&nbsp;&nbsp;// damages are useless if not true  
bool Food &nbsp;&nbsp;&nbsp;// there is food in the game???  
float Mass &nbsp;&nbsp;&nbsp;// used for physic, compare with vanilla weapons for a realistic value  
float MaxThrowDamage  
float MinThrowDamage  
float MinThrowVelocity &nbsp;&nbsp;&nbsp;// **need to be set or the weapon will slide indefinitely when thrown**  
float MinThrowVelocitySqr &nbsp;&nbsp;&nbsp;// **need to be set or the weapon will slide indefinitely when thrown**   
int NumBlocksBeforeDamage  
int NumHitsBeforeDamage  
bool PlayerUseTwoHandsWithoutShield  
float BlockStrength  
bool CanCutHair  
bool CanHoldWithShield  
bool CanHoldWithShieldPlayer  
bool CanKillPursuers  
bool CanLungeStab  
bool CanLungeSwing  
bool CanUseGunHold  
float DamageAmountForEnemies &nbsp;&nbsp;&nbsp;// players got 1.0 health, ex 0.2 will do 20% max health  
float DamageMultiplierForDownedEnemies  
float DeadHitForceMod  
float ExplodeVoxelChance  
float ExplodeVoxelForceMax  
float ExplodeVoxelForceMin  
float ExplodeVoxelSize  
float ExtraWeaponRangeForEnemies  
ushort Gold    
float HitForce  
float ImpactForce  
bool IsGun  
bool IsShield  
float KnockbackForce  
float KnockdownChance  
float MaxDamage  
float MinDamage  
bool Shock  
float StartAttackTime  
float WeaponDamageAmountOnBlock  
float WeaponDamageAmountOnHit  
