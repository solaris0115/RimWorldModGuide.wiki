CE는 두 가지 새로운 패치 작업을 추가하여 호환성 패치를 쉽게 만들 수 있습니다.

### PatchOperationFindMod
```xml
< Operation  Class = " CombatExtended.PatchOperationFindMod " > 
  < modName > YourModNameHere </ modName > 
</ Operation >
```
이 조작은, 지정된 mod가 현재로드되고있는 경우에 성공을보고합니다. 의도 된 사용은 PatchOperationSequence를 사용하여 첫 번째 작업을 수행 한 다음 모든 호환성 패치를 수행하는 것입니다.

modName : About.xml에 정의 된대로 mod의 이름

### PatchOperationMakeGunCECompatible
```xml
  <Operation Class="CombatExtended.PatchOperationMakeGunCECompatible">
    <defName></defName>
    <statBases></statBases>
    <costList></costList>
    <Properties></Properties>
    <AmmoUser></AmmoUser>
    <FireModes></FireModes>
    <weaponTags></weaponTags>
    <researchPrerequisite></researchPrerequisite>
  </Operation>
```

이 작업은 자주 사용하는 기능을 하나의 작업으로 결합하여 CE 호환성을 위해 총을 패치 할 때 복사 붙여 넣기를 줄이는 것을 의미합니다.

defName : 총의 defName. 즉, Gun_Pistol을 사용할 바닐라 권총을 패치하십시오.

statBases : 총의 statBases입니다. 여기에 지정한 모든 통계는 총의 def에 추가됩니다. 총에 이미 특정 값이 정의되어 있으면 새로운 값으로 대체합니다. 그러면 AccuracyTouch / Short / 등도 자동으로 제거됩니다. CE에 의해 사용되지 않기 때문에 통계. def에 statBases 노드가 없으면 자동으로 추가됩니다.

costList : 이 값을 지정하면 총의 costList가이 값으로 대체됩니다. 이것은 def의 비용리스트에있는 모든 성분을 제거하고 PatchOperation에 지정된 것만 남겨 둡니다. def에 costList 노드가 없으면 추가됩니다.

속성 : 자동으로 총의 바닐라 원동사를 모두 제거하고 여기에 지정된 동사로 바꿉니다. Verb_MeleeAttack에 영향을주지 않습니다.

AmmoUser : 주어진 CompProperties가있는 CompAmmoUser를 def에 추가합니다. 사용 <AmmoUser />하면 기본 설정으로 광고가 작성됩니다. 총에 CompAmmoUser를 설치하지 않으려면이 항목을 패치에서 제거하십시오. def에 comps 노드가 없으면 추가됩니다.

FireModes : AmmoUser와 동일하지만 CompFireMode의 경우.

weaponTags : 이것은 나열된 태그를 총의 def에 추가합니다. 총 def가 weaponTags 노드를 가지고 있지 않다면, 그것을 추가 할 것입니다. 기존 태그에는 영향을주지 않습니다.

researchPrerequisite : 이것이 지정되면 recipeMaker의 연구 전제 조건을 무시합니다. WWII 이후 시대의 총기류의 경우 전제 조건은 CE_AdvancedFirearms 여야하며, 총에 자체 전제 조건 (예 : 충전 샷)이 있거나 건설이 매우 간단하지 않은 경우 (예 : 현대 리볼버).


### 예제

High Caliber mod에 대한 가상의 호환성 패치를 사용하여 패치의 모양을 보여주는 예제입니다 :
```xml
<? <xml version = " 1.0 " encoding = " utf-8 " >> 
< Patch > 

  < Operation  Class = " PatchOperationSequence " > 
    < 성공 > 항상 </ 성공 > 
    < operations > 
      < li  Class = " CombatExtended.PatchOperationFindMod " > 
        < modName > 높은 구경 측정기 </ modName >> <! - FN 다섯 - 일곱 -> 
      < 리 클래스 = " CombatExtended.PatchOperationMakeGunCECompatible " > 
        < defName > Gun_Fiveseven_HC </ defName > 
        < statBases > 
          < 미사 > 0.61 </ 질량 > 
          < RangedWeapon_Cooldown > 0.37 </ RangedWeapon_Cooldown > 
          < 시야 효율 > 0.35 </ 시력 효율 > 
          < ShotSpread > 0.17 </ ShotSpread >

       
          < SourFactor > 0.9 </ SwayFactor > 
          < Bulk > 2.08 </ Bulk > 
          < WorkToMake > 5000 </ WorkToMake > 
        </ statBases > 
        < costList > 
          < Steel > 25 </ Steel > 
          < Component > 2 </ Component > 
        </ costList > 
        < Properties > 
          < verbClass > CombatExtended.Verb_ShootCE </ verbClass >
          < hasStandardCommand > 진정한 </ hasStandardCommand > 
          < projectileDef > Bullet_FN57x28mm_FMJ </ projectileDef > 
          < warmupTime > 0.6 </ warmupTime > 
          < 범위 > 12 </ 범위 > 
          < soundCast > ShotFiveseven </ soundCast > 
          < soundCastTail > GunTail_Light </ soundCastTail > 
          < muzzleFlashScale > 9 </ muzzleFlashScale > 
        </ 등록 정보 >
        < AmmoUser > 
          < magazineSize > 20 </ magazineSize > 
          < reloadTime > 4 </ reloadTime > 
          < ammoSet > AmmoSet_FN57x28mm </ ammoSet > 
        </ AmmoUser > 
        < FireModes /> 
        < weaponTags > 
          < 리 > CE_Sidearm </ 리 > 
          < 리 > CE_AI_Pistol </ li > 
          < li >CE_OneHandedWeapon </ li >
        </ weaponTags > 
        </ researchPrerequisite > CE_AdvancedFirearms </ researchPrerequisite > 
      </ 리 > <! - SVU -> 
      < 리 클래스 = " CombatExtended.PatchOperationMakeGunCECompatible " > 
        < defName > Gun_DragunovSVU_HC </ defName > 
        < statBases > 
          < 미사 > 4.20 </ Mass > 
          < RangedWeapon_Cooldown > 0.37 </ RangedWeapon_Coldown

       > 
          < SightFfficor > 1.24 </ SightEfficiency > 
          < ShotSpread > 0.06 </ ShotSpread > 
          < SwayFactor > 1.33 </ SwayFactor > 
          < Bulk > 8.7 </ Bulk > 
          < WorkToMake > 18000 </ WorkToMake > 
        </ statbase > 
        < costList > 
          < Steel > 60 </ Steel > 
          < 성분 > 3 </ 구성 요소 >
        </ costList > 
        < 속성 > 
          < verbClass > CombatExtended.Verb_ShootCE </ verbClass > 
          < hasStandardCommand > 진정한 </ hasStandardCommand > 
          < projectileDef > Bullet_762x54mmR_FMJ </ projectileDef > 
          < warmupTime > 1.5 </ warmupTime > 
          < 범위 > 75 </ 범위 > 
          < soundCast > ShotSVU </ soundCast > 
        </ 등록 정보 >
        < AmmoUser > 
          < magazineSize > 10 </ magazineSize > 
          < reloadTime > 4.5 </ reloadTime > 
          < ammoSet > AmmoSet_762x54mmR </ ammoSet > 
        </ AmmoUser > 
        < FireModes > 
          < aiAimMode > AimedShot </ aiAimMode > 
        </ FireModes > 
        < weaponTags > 
          < li > CE_AI_Rifle </ li >
        </weaponTags > 
        </ researchPrerequisite > CE_AdvancedFirearms </ researchPrerequisite > 
      </ li > <! - etc .. > 
    </ operations > 
  </ Operation > 
</ Patch >
```



