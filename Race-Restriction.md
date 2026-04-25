Race Restrictions를 사용하면 연구 프로젝트, 의류, 무기 등 다양한 게임 메커니즘을 종족이 사용할 수 있게 하거나 반대로 막을 수 있습니다.

Race Restrictions는 <code>alienRace</code> 안에 <code>raceRestriction</code> 태그를 넣어 추가합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <raceRestriction>
      <!-- race restrictions are listed here -->
    </raceRestriction>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

별도 언급이 없다면 모든 Race Restriction은 선택 사항입니다.

## 의류

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<apparelList>
  <li>Apparel_YourRaceArmor</li>
</apparelList>
```
</td><td>
오직 종족만 착용할 수 있는 의류를 설정합니다.<br/><br/>
여러 종족이 같은 제한 의류를 공유할 수도 있습니다. 자신의 목록에 그 의류가 들어 있는 종족이라면 누구나 착용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<whiteApparelList>
  <li>Apparel_Duster</li>
  <li>Apparel_AlienRaceGear</li>
</whiteApparelList>
```
</td><td>
종족이 착용할 수는 있지만, 종족 전용으로 제한되지는 않는 의류를 설정합니다.<br/><br/>
보통 <code>onlyUseRaceRestrictedApparel</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackApparelList>
    <li>Apparel_Tuque</li>
    <li>Apparel_Parka</li>
</blackApparelList>
```
</td><td>
종족이 착용할 수 없는 의류를 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyUseRaceRestrictedApparel>
  true
</onlyUseRaceRestrictedApparel>
```
</td><td>
`true`로 설정하면 종족은 <code>apparelList</code>나 <code>whiteApparelList</code>에 있는 의류만 착용할 수 있습니다.
</td></tr>
</tbody>
</table>

## 무기

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<weaponList>
  <li>Weapon_AlienRaceGun</li>
</weaponList>
```
</td><td>
오직 종족만 장비할 수 있는 무기를 설정합니다.<br/><br/>
여러 종족이 같은 제한 무기를 공유할 수도 있습니다. 자신의 목록에 그 무기가 들어 있는 종족이라면 누구나 장비할 수 있습니다.
</td></tr>
<tr><td>

```xml
<whiteWeaponList>
  <li>MeleeWeapon_BreachAxe</li>
  <li>CustomAlienWeapon</li>
</whiteWeaponList>
```
</td><td>
종족이 장비할 수는 있지만, 종족 전용으로 제한되지는 않는 무기를 설정합니다.<br/><br/>
보통 <code>onlyUseRaceRestrictedWeapons</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackWeaponList>
    <li>Gun_ChargeRifle</li>
    <li>MeleeWeapon_LongSword</li>
</blackWeaponList>
```
</td><td>
종족이 장비할 수 없는 무기를 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyUseRaceRestrictedWeapons>
  true
</onlyUseRaceRestrictedWeapons>
```
</td><td>
`true`로 설정하면 종족은 <code>weaponList</code>나 <code>whiteWeaponList</code>에 있는 무기만 장비할 수 있습니다.
</td></tr>
</tbody>
</table>

## 건물

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<buildingList>
  <li>Building_AlienBuilding</li>
</buildingList>
```
</td><td>
오직 종족만 건설할 수 있는 건물을 설정합니다.<br/><br/>
종족 제한이 걸린 건물은 해당 종족 구성원이 플레이어 식민지에 들어오기 전까지 Architect 메뉴에 표시되지 않습니다. 이 목록은 캐시되므로, 그런 종족이 식민지에 합류한 뒤 메뉴에 반영되기까지 게임 내 시간으로 2~3시간 정도 걸릴 수 있습니다.
</td></tr>
<tr><td>

```xml
<whiteBuildingList>
  <li>SculptureSmall</li>
</whiteBuildingList>
```
</td><td>
종족이 건설할 수는 있지만, 종족 전용으로 제한되지는 않는 건물을 설정합니다.<br/><br/>
보통 <code>onlyBuildRaceRestrictedBuildings</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackBuildingList>
    <li>SculptureGrand</li>
</blackBuildingList>
```
</td><td>
종족이 건설할 수 없는 건물을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyBuildRaceRestrictedBuildings>
  true
</onlyBuildRaceRestrictedBuildings>
```
</td><td>
`true`로 설정하면 종족은 <code>buildingList</code>나 <code>whiteBuildingList</code>에 있는 건물만 건설할 수 있습니다.
</td></tr>
</tbody>
</table>

## 제조법

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<recipeList>
  <li>Refine_AlienMaterial</li>
</recipeList>
```
</td><td>
오직 종족만 작업할 수 있는 제조법을 설정합니다.<br/><br/>
수술 제조법을 포함해 어떤 <code>RecipeDef</code>든 지정할 수 있습니다.
</td></tr>
<tr><td>

```xml
<whiteRecipeList>
  <li>Make_StoneBlocksAny</li>
</whiteRecipeList>
```
</td><td>
종족이 작업할 수는 있지만, 종족 전용으로 제한되지는 않는 제조법을 설정합니다.<br/><br/>
보통 <code>onlyDoRaceRestrictedRecipes</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackRecipeList>
    <li>Make_Kibble</li>
</blackRecipeList>
```
</td><td>
종족이 작업할 수 없는 제조법을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyDoRaceRestrictedRecipes>
  true
</onlyDoRaceRestrictedRecipes>
```
</td><td>
`true`로 설정하면 종족은 <code>recipeList</code>나 <code>whiteRecipeList</code>에 있는 제조법만 작업할 수 있습니다.
</td></tr>
</tbody>
</table>

## 식물

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<plantList>
  <li>Plant_AlienCrop</li>
</plantList>
```
</td><td>
오직 종족만 파종하거나 수확할 수 있는 식물을 설정합니다.
</td></tr>
<tr><td>

```xml
<whitePlantList>
  <li>Plant_Potato</li>
</whitePlantList>
```
</td><td>
종족이 파종하거나 수확할 수는 있지만, 종족 전용으로 제한되지는 않는 식물을 설정합니다.<br/><br/>
보통 <code>onlyDoRaceRestrictedPlants</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackPlantList>
    <li>Plant_Smokeleaf</li>
</blackPlantList>
```
</td><td>
종족이 파종하거나 수확할 수 없는 식물을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyDoRaceRestrictedPlants>
  true
</onlyDoRaceRestrictedPlants>
```
</td><td>
`true`로 설정하면 종족은 <code>plantList</code>나 <code>whitePlantList</code>에 있는 식물만 파종하거나 수확할 수 있습니다.
</td></tr>
</tbody>
</table>

## 특성

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<traitList>
  <li>Plant_AlienCrop</li>
</traitList>
```
</td><td>
오직 종족 구성원만 생성 시 가질 수 있는 특성을 설정합니다.
</td></tr>
<tr><td>

```xml
<whiteTraitList>
  <li>Plant_Potato</li>
</whiteTraitList>
```
</td><td>
종족 구성원이 생성 시 가질 수는 있지만, 종족 전용으로 제한되지는 않는 특성을 설정합니다.<br/><br/>
보통 <code>onlyGetRaceRestrictedTraits</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackTraitList>
    <li>Plant_Smokeleaf</li>
</blackTraitList>
```
</td><td>
종족 구성원이 생성 시 가질 수 없는 특성을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyGetRaceRestrictedTraits>
  true
</onlyGetRaceRestrictedTraits>
```
</td><td>
`true`로 설정하면 종족은 <code>traitList</code>나 <code>whiteTraitList</code>에 있는 특성만 생성 시 가질 수 있습니다.
</td></tr>
</tbody>
</table>

## 음식

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<foodList>
  <li>MealAlienNutrientPack</li>
</foodList>
```
</td><td>
오직 종족만 먹을 수 있는 음식을 설정합니다.
</td></tr>
<tr><td>

```xml
<whiteFoodList>
  <li>MealLavish</li>
</whiteFoodList>
```
</td><td>
종족이 먹을 수는 있지만, 종족 전용으로 제한되지는 않는 음식을 설정합니다.<br/><br/>
보통 <code>onlyEatRaceRestrictedFood</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackFoodList>
    <li>MealNutrientPaste</li>
</blackFoodList>
```
</td><td>
종족이 먹을 수 없는 음식을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyEatRaceRestrictedFood>
  true
</onlyEatRaceRestrictedFood>
```
</td><td>
`true`로 설정하면 종족은 <code>foodList</code>나 <code>whiteFoodList</code>에 있는 음식만 먹을 수 있습니다.
</td></tr>
</tbody>
</table>

## 동물

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<petList>
  <li>MealAlienNutrientPack</li>
</petList>
```
</td><td>
오직 종족만 길들일 수 있는 동물을 설정합니다.
</td></tr>
<tr><td>

```xml
<whitePetList>
  <li>MealLavish</li>
</whitePetList>
```
</td><td>
종족이 길들일 수는 있지만, 종족 전용으로 제한되지는 않는 동물을 설정합니다.<br/><br/>
보통 <code>onlyTameRaceRestrictedPets</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackPetList>
    <li>MealNutrientPaste</li>
</blackPetList>
```
</td><td>
종족이 길들일 수 없는 동물을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyTameRaceRestrictedPets>
  true
</onlyTameRaceRestrictedPets>
```
</td><td>
`true`로 설정하면 종족은 <code>petList</code>나 <code>whitePetList</code>에 있는 동물만 길들일 수 있습니다.
</td></tr>
</tbody>
</table>

## 제노타입 및 유전자 (Biotech DLC 전용)

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<xenotypeList>
  <li>MyCustomXenotype</li>
  <li>AnotherXenotype</li>
</xenotypeList>
```
</td><td>
오직 종족 구성원만 가질 수 있는 제노타입을 설정합니다.
</td></tr>
<tr><td>

```xml
<whiteXenotypeList>
  <li>SharedXenotype</li>
  <li>AnotherSharedXenotype</li>
</whiteXenotypeList>
```
</td><td>
종족이 가질 수는 있지만, 종족 전용으로 제한되지는 않는 제노타입을 설정합니다.<br/><br/>
보통 <code>onlyUseRaceRestrictedXenotypes</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackXenotypeList>
  <li>UnwantedXenotype</li>
  <li>IncompatibleXenotype</li>
</blackXenotypeList>
```
</td><td>
종족이 가질 수 없는 제노타입을 설정합니다.
</td></tr>
<tr><td>

```xml
<onlyUseRaceRestrictedXenotypes>
  true
</onlyUseRaceRestrictedXenotypes>
```
</td><td>
`true`로 설정하면 종족은 <code>xenotypeList</code>나 <code>whiteXenotypeList</code>에 있는 제노타입만 가질 수 있습니다.
</td></tr>
<tr><td>

```xml
<geneList>
  <li>MyCustomGene</li>
  <li>AnotherCustomGene</li>
</geneList>
```
</td><td>
오직 종족 구성원만 가질 수 있는 유전자를 설정합니다.
</td></tr>
<tr><td>

```xml
<whiteGeneList>
  <li>Hemogenic</li>
  <li>FacialRidges</li>
</whiteGeneList>
```
</td><td>
종족이 가질 수는 있지만, 종족 전용으로 제한되지는 않는 유전자를 설정합니다.<br/><br/>
보통 <code>onlyHaveRaceRestrictedGenes</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<whiteGeneTags>
  <li>HairStyle</li>
  <li>BeardStyle</li>
  <li>Voice</li>
</whiteGeneTags>
```
</td><td>
<code>whiteGeneList</code>와 비슷하지만, 특정 <code>GeneDef</code> 대신 <code>exclusionTags</code>를 기준으로 지정할 때 사용합니다.
</td></tr>
<tr><td>

```xml
<blackGeneList>
  <li>UnwantedGene</li>
  <li>AnotherUnwantedGene</li>
</blackGeneList>
```
</td><td>
종족이 가질 수 없는 유전자를 설정합니다.
</td></tr>
<tr><td>

```xml
<blackGeneTags>
  <li>Tail</li>
  <li>PsychicAbility</li>
</blackGeneTags>
```
</td><td>
<code>blackGeneList</code>와 비슷하지만, 특정 <code>GeneDef</code> 대신 <code>exclusionTags</code>를 기준으로 지정할 때 사용합니다.
</td></tr>
<tr><td>

```xml
<blackEndoCategories>
  <li>HairColor</li>
  <li>BodyType</li>
</blackEndoCategories>
```
</td><td>
종족이 가질 수 없는 엔도유전자 카테고리를 설정합니다.<br/><br/>
유효한 값은 다음과 같습니다: None, Melanin, HairColor, Ears, Nose, Jaw, Hands, Headbone, Head, BodyType, Voice
</td></tr>
<tr><td>

```xml
<onlyHaveRaceRestrictedGenes>
  true
</onlyHaveRaceRestrictedGenes>
```
</td><td>
`true`로 설정하면 종족은 <code>geneList</code>나 <code>whiteGeneList</code>에 있는 유전자만 가질 수 있습니다.
</td></tr>
</tbody>
</table>

## 번식 (Biotech DLC 전용)

별도 언급이 없다면, 모든 번식 제한은 어머니 쪽 기준으로 해석합니다.

추가적인 번식 및 아동 관련 설정은 [[일반 설정|General-Settings]]도 함께 참고하세요.

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<reproductionList>
  <li>UniqueSubRace</li>
  <li>AnotherSubRace</li>
</reproductionList>
```
</td><td>
오직 종족 구성원만 번식할 수 있는 종족을 설정합니다.
</td></tr>
<tr><td>

```xml
<whiteReproductionList>
  <li>AnotherRace</li>
  <li>YetAnotherRace</li>
</whiteReproductionList>
```
</td><td>
종족이 번식할 수는 있지만, 종족 전용으로 제한되지는 않는 상대 종족을 설정합니다.<br/><br/>
보통 <code>onlyReproduceWithRestrictedRaces</code>와 함께 사용합니다.
</td></tr>
<tr><td>

```xml
<blackReproductionList>
  <li>UnwantedXenotype</li>
  <li>IncompatibleXenotype</li>
</blackReproductionList>
```
</td><td>
종족이 번식할 수 없는 종족을 설정합니다.
</td></tr>
<tr><td>

```xml
<canReproduce>true</canReproduce>
```
</td><td>
`false`로 설정하면 종족은 임신할 수 없습니다.<br/><br/>
보통 난생처럼 번식 능력은 있지만 살아 있는 새끼를 낳지는 않는 종족에 사용합니다.<br/><br/>
참고: 이 필드는 RimWorld 1.4용 HAR 초기 개발 버전에서 <code>canGetPregnant</code>에서 바뀐 이름입니다.
</td></tr>
<tr><td>

```xml
<canReproduceWithSelf>true</canReproduceWithSelf>
```
</td><td>
`false`로 설정하면 종족의 여성 구성원은 종족의 남성 구성원에게 임신할 수 없습니다.<br/><br/>
다른 종족과만 교배할 수 있는 종족에 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<onlyReproduceWithRestrictedRaces>
  true
</onlyReproduceWithRestrictedRaces>
```
</td><td>
`false`로 설정하면 종족은 <code>reproductionList</code>나 <code>whiteReproductionList</code>에 있는 종족과만 번식할 수 있습니다.<br/><br/>
기본적으로 모든 인간형 종족은 교배할 수 있습니다.
</td></tr>
</tbody>
</table>

## 추가 설정

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<researchList>
  <li>
    <projects>
      <li>CustomResearchDef</li>
      <li>AnotherResearchDef</li>
    </projects>
  </li>
</researchList>
```
or
```xml
<researchList>
  <li>
    <projects>
      <li>RestrictedResearch</li>
    </projects>
    <apparelList>
       <li>Apparel_AlienGoggles</li>
       <li>Apparel_AlienLabCoat</li>
    </apparelList>
  </li>
</researchList>

```
</td><td>
연구 프로젝트를 종족만 연구할 수 있도록 제한하는 데 사용할 수 있습니다.<br/><br/>
원한다면 해당 연구를 수행할 때 반드시 착용해야 하는 의류도 설정할 수 있으며, 서로 다른 연구 프로젝트마다 다른 의류 조건을 별도 목록 항목으로 지정할 수도 있습니다.
</td></tr>
<tr><td>

```xml
<conceptList>
  <li>AlienRace_Abilities</li>
  <li>AlienRace_SpecialFood</li>
</conceptList>
```
</td><td>
종족 구성원이 플레이어 식민지에 합류했을 때 자동으로 발동되는 <code>ConceptDef</code>를 설정합니다.<br/><br/>
이 항목들은 게임 UI 오른쪽 위의 Learning Helper에 표시되며, 종족용 안내 정보나 튜토리얼을 제공하는 데 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<workGiverList>
  <li>WorkGiver_AlienRaceWork</li>
  <li>WorkGiver_AlienRaceMaintenance</li>
</workGiverList>

```
</td><td>
오직 종족 구성원만 배정될 수 있는 <code>WorkGiverDef</code>를 설정합니다.<br/><br/>
특정 작업대를 사용할 수 있게 하거나 막는 식으로 작업 옵션을 제한할 때 유용합니다.
</td></tr>
</tbody>
</table>
