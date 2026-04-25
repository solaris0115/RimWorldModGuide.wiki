이 문서는 RimWorld 1.5 및 예정된 Anomaly DLC에 대응하기 위한 Humanoid Alien Races용 바닐라 변경점과 호환성 업데이트 가이드입니다. 아직 작업 중인 문서이며 새로운 정보가 확인될 때마다 갱신됩니다. 최신 정보는 **[Alien Races 디스코드](http://discord.gg/XMCRj46)**에서 확인해 주세요.

이 문서는 주로 Humanoid Alien Races와 직접 관련된 게임 변경점을 다룹니다. 보다 넓은 범위의 게임 변경 기록은 일반 RimWorld Wiki의 [RimWorld 1.5 Mod Updates](https://rimworldwiki.com/wiki/Modding_Tutorials/RimWorld_1.5_Mod_Updates) 문서를 함께 참고하세요.

현재 개발 버전의 Humanoid Alien Races는 GitHub의 Dev 브랜치를 내려받거나, Steam Workshop의 **[Humanoid Alien Races - Dev](https://steamcommunity.com/sharedfiles/filedetails/?id=2640710953)**를 통해 사용할 수 있습니다. 이 버전은 라이브 HAR와 다른 `packageId`를 사용하므로, 모드가 누락된 의존성 오류를 낼 수 있습니다. 이는 정상이며 무시해도 됩니다. 다만 둘을 동시에 로드하면 게임이 망가집니다.

# RimWorld 핵심 변경점

## ```BackstoryDef```
`baseDesc` 필드는 이제 다른 바닐라 Def 타입과 일관성을 맞추기 위해 `description`으로 바뀌었습니다.

바닐라 `BackstoryDef`의 스킬 표기 방식도 커스텀 파서를 통해 개선되었습니다.
```xml
<skillGains>
  <Construction>4</Construction>
  <Crafting>2</Crafting>
  <Mining>2</Mining>
  <Plants>2</Plants>
  <Artistic>-1</Artistic>
  <Cooking>-1</Cooking>
  <Shooting>-1</Shooting>
</skillGains>
```
예전 `<key><value>` 표기법에서 변환할 때는 아래 정규식을 사용할 수 있습니다.
```
<li>\s*<key>(.*)</key>\s*<value>(.*)</value>\s*</li>

<$1>$2</$1>
```
이 정규식으로 파일 전체를 검색 및 치환할 수 있으므로, 일일이 수동 변경하지 않아도 됩니다. 아래는 Notepad++에서 정규식 검색/치환을 사용하는 예시입니다.

![Regular expression search and replace in Notepad++](https://i.imgur.com/supZDeG.png)

HAR 전용 `forcedTraitsChance`와 `disallowedTraitsChance`도 새 구문으로 바뀌었습니다. 아래 HAR 전용 섹션을 참고하세요.

## ```BodyDef```
인간 `BodyDef`에는 다음과 같은 변경이 있습니다.
* 혀의 coverage 값이 0에서 0.001로 바뀌었습니다. 손상 시 공격이 오류를 내는 문제를 막기 위한 것으로 보입니다.
* 왼쪽/오른쪽 눈에 `visibleHediffRots` 태그가 추가되었습니다. 이는 그 눈의 hediff를 어떤 회전 방향에서 그릴지 정하는 목록입니다.
* 왼쪽 눈, 왼쪽 귀, 왼쪽 어깨, 쇄골, 왼팔, 왼손에 `flipGraphic` 태그가 추가되었습니다. 폰이 안전한 곳으로 기어갈 때처럼 애니메이션 시스템에서 쓰이는 것으로 보입니다.

## ```FleshTypeDef```
이제 `isOrganic` 플래그가 있으며, `RaceProperties.IsFlesh`는 mechanoid에 대해서만 하드코딩으로 false를 반환하는 대신 이 값을 확인합니다.

## ```LifeStageDef```
커스텀 생애 단계는 바닐라 카메라가 멀리 줌아웃됐을 때 사용할 `silhouetteGraphicData`를 따로 정의할 수 있습니다. 자세한 내용은 바닐라 인간형 `LifeStageDef`를 참고하세요.

## ```PawnKindDef```
* `MutantDef` 타입의 `mutant` 필드가 추가되었습니다. 아마 Anomaly와 관련이 있을 것으로 보입니다.
* `studiableAsPrisoner`도 추가되었으며, 이것도 Anomaly와 관련 있을 가능성이 큽니다.
* `canStrip` - 현재는 메카 계열 kind에서 사용됩니다.
* `nakedChance` - 0~1 값이며, `specificApparelRequirements`를 제외한 모든 의류 생성을 건너뛸 확률을 설정합니다. 식민지 주민이 아닌 kind에서만 작동합니다.

## ```RaceProperties```
* `deathActionWorkerClass`는 더 많은 설정과 일부 캐싱 기능을 가진 `DeathActionProperties` 객체인 `deathAction`으로 대체되었습니다.
* `doesntMove` - 설정하면 이동 능력이 15% 아래로 떨어져도 폰이 Downed로 간주되지 않습니다.
* `renderTree` - 이 종족에 사용할 `PawnRenderTreeDef`를 설정합니다. _`Human` ThingDef를 상속한다면, BodyAddon을 쓰지 않고 완전히 커스텀 렌더링을 하는 경우가 아니라면 대부분 바꿀 필요가 없습니다. `BasePawn`을 상속한다면 `renderTree`를 `Humanlike`로 설정해야 합니다._
* `startingAnimation` - 새 `AnimationDef` 객체입니다. Core 종족에서는 사용되지 않으며 아마 Anomaly 관련일 가능성이 큽니다.
* `linkedCorpseKind` - 다른 종족의 시체를 이 종족이 사용하게 할 수 있습니다. Core에서는 쓰이지 않으며, 이것도 Anomaly 기능일 가능성이 큽니다.
* `canOpenFactionlessDoors` - 기본값은 `true`이며 현재 Core 종족 중 이 값을 덮어쓰는 경우는 없습니다.
* `alwaysAwake` - 의식 수치가 30% 아래로 떨어져도 종족을 의식 있는 상태로 간주하게 합니다. Core 종족에서는 사용되지 않습니다.
* `alwaysViolent` - 폰 생성에서 지름길처럼 사용됩니다. `true`면 작업 태그와 Manipulation 검사를 건너뜁니다.
* `isImmuneToInfection` - `true`면 이 종족은 질병이나 lung rot에 걸리지 않습니다.
* `bleedRateFactor` - 기본값은 1.0이며, 부상과 결손 부위 계산에 곱해집니다. 이 값이 0이면 `Pawn_HealthTracker`는 `CanBleed=false`를 반환합니다.
* `canBecomeShambler` - 아마 Anomaly 관련일 것으로 보입니다.
* `disableIgniteVerb` - 적대 상태일 때 이 종족이 건물에 불을 지르는 것을 막습니다.
* `detritusLeavings` - 이 종족 구성원이 죽었을 때 생성될 수 있는 항목 목록입니다.
* `overrideShouldHaveAbilityTracker` - `true`면 Humanlike도 mechanoid도 아니더라도 이 종족에 `Pawn_AbilityTracker`를 생성합니다. HAR 종족에는 영향이 없습니다.
* `ShouldHaveAbilityTracker` 프로퍼티 - 위 필드와 Humanlike, IsMechanoid 여부를 함께 읽습니다.
* `hasMeat` - 기본값은 `true`입니다. `false`면 이 종족용 고기 def가 생성되지 않습니다.
* `hasCorpse` - 기본값은 `true`입니다. `false`면 이 종족은 시체를 남기지 않습니다.
* `corpseHiddenWhileUndiscovered` - `true`면 이 종족의 시체는 `HiddenItemsManager`에 들어가며, 플레이어가 처음 보기 전까지 저장소 필터에 나타나지 않습니다.
* `soundMoving` - 새 `SoundDef` 필드입니다. 폰이 actively 이동하는 동안 재생되고 유지되는 Sustainer 사운드를 지정할 수 있습니다.
* 이제 `Animal` 프로퍼티는 `!ToolUser && IsFlesh`뿐 아니라 `!IsAnomalyEntity`도 함께 검사합니다.
* `bloodDef`는 비워 두더라도 더 이상 `Filth_Blood`를 기본값으로 사용하지 않습니다. `bloodDef`가 없는 폰은 건강 탭에서 출혈이 표시되지 않고, 출혈사도 하지 않으며, 다쳤을 때 filth도 남기지 않습니다. **`BasePawn`을 상속하는 종족은 정상적으로 피를 흘리게 하려면 반드시 이 필드를 추가해야 합니다. 그렇지 않으면 상처 치료도 정상적으로 되지 않습니다.**
* `bloodSmearDef` - 기본값은 `null`입니다. 폰이 출혈 상태로 기어갈 때 사용할 혈흔 filth Def를 정의합니다.

## 기타
* 이제 시체 `ThingDef`에도 원본 종족의 `RaceProperties`가 복사됩니다. 예전에 `def.race != null`만으로 `ThingDef`가 종족인지 판별했다면 시체도 걸려들 수 있으므로, 이제는 `!def.IsCorpse`도 함께 확인해야 합니다.

# Humanoid Alien Races

아래는 RimWorld 1.5용 Humanoid Alien Races 프레임워크의 변경점입니다.

## Human ThingDef

이제 바닐라에서 `Human` ThingDef에 `Name` 속성이 붙었습니다. 예전에 종족의 `ParentName`으로 `HumanRace`를 사용했다면 이제 `Human`으로 바꿔야 합니다.

`BasePawn`을 직접 상속한다면, 종족에 Humanlike render tree를 추가해야 합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <race>
    <renderTree>Humanlike</renderTree>
  </race>
</AlienRace.ThingDef_AlienRace>
```

## 프레임워크 Def

호환성 안전성을 위해 아래 HAR Def 항목에는 접두사가 추가되었습니다.
* AlienRaceSettings_Humans (RaceSettings) -> HAR_AlienRaceSettings_Humans
* alienCorpseCategory (ThingCategoryDef) -> HAR_AlienCorpseCategory
* XenophobeVsXenophile (ThoughtDef) -> HAR_XenophobeVsXenophile
* XenophobiaVsAlien (ThoughtDef) -> HAR_XenophobiaVsAlien
* AlienVsXenophobia (ThoughtDef) -> HAR_AlienVsXenophobia
* Xenophobia (TraitDef) -> HAR_Xenophobia

## 제거된 필드

이전에 `Obsolete`로 표시되었던 아래 필드들은 이제 완전히 제거되었습니다.
* ThingDef_AlienRace/alienRace/alienPartGenerator/getsGreyAt - use oldHairAgeRange, oldHairAgeCurve, or oldHairColorGen instead.
* ThingDef_AlienRace/alienRace/alienPartGenerator/headOffsetSpecific - marked obsolete prior to 1.4, use headOffsetDirectional instead.
* ThingDef_AlienRace/alienRace/alienPartGenerator/headFemaleOffsetSpecific - Renamed to headFemaleOffsetDirectional, which was marked Obsolete prior to 1.4.

## 특성

`forcedTraitsChance`와 `disallowedTraitsChance`는 특정 무작위 결과를 만들 수 있는 재귀 옵션 표기법으로 업그레이드되었습니다. 이 방식은 종족 정의의 `forcedRaceTraitEntries`와 `disallowedRaceTraitEntries`에도 동일하게 적용됩니다.

아래 예시에서는 생성된 폰이 50% 확률로 `Hard Worker` 또는 `Industrious`를 가지며, `Slowpoke`는 가질 수 없습니다.
```xml
<forcedTraitsChance>
  <li>
    <options>
      <li>
        <defName Degree="1">Industriousness</defName>
      </li>
      <li>
        <defName Degree="2">Industriousness</defName>
      </li>
    </options>
    <count>1</count>
    <chance>50</chance>
  </li>
</forcedTraitsChance>
<disallowedTraitsChance>
  <li>
    <defName Degree="-1">SpeedOffset</defName>
  </li>
</disallowedTraitsChance>
```

아래 예시에서는 남성 폰에게는 `Tough`, 여성 폰에게는 `Pretty` 특성이 부여됩니다.
```xml
<forcedTraitsChance>
  <li>
    <defName>Tough</defName>
    <commonalityFemale>0</commonalityFemale>
  </li>
  <li>
    <defName Degree="1">Beauty</defName>
    <commonalityMale>0</commonalityMale>
  </li>
</forcedTraitsChance>
```

## BodyAddons

BodyAddon 렌더링 조건은 이제 필수적인 새 중첩 구문을 사용합니다. 아래 예시는 전부 선택 사항이며, 필요한 것만 사용하면 됩니다.
```xml
<conditions>
  <!-- Draw for the specified stages -->
  <!-- i.e. if you want to replicate drawnDesiccated=false, then use Fresh,Rotting -->
  <RotStage>Fresh,Rotting,Dessicated</RotStage>

  <!-- Draw if the specified body part exists and is not destroyed -->
  <BodyPart>
    <bodyPart>BodyPartDef</bodyPart>
    <bodyPartLabel>distinguishing label</bodyPartLabel>
    <drawWithoutPart>false</drawWithoutPart>
  </BodyPart>

  <!-- Draw only for the specified drafted state -->
  <Drafted>true</Drafted>

  <!-- Draw only if the pawn is actively using the specified JobDef -->
  <Job>LayDown</Job>

  <!-- Draw only if the pawn is in the specified movement state -->
  <Moving>false</Moving>

  <!-- Hide if certain apparel is being worn -->
  <Apparel>
    <hiddenUnderApparelFor>
      <li>Head</li>
      <li>Torso</li>
      <li>Legs</li>
    </hiddenUnderApparelFor>
    <hiddenUnderApparelTag>
      <li>Warcasket</li>
    </hiddenUnderApparelTag>
  </Apparel>

  <!-- Draw only if the specified apparel is worn -->
  <ApparelDef>
    <apparel>Apparel_Tribalwear</apparel>
    <stuff>Leather_Human</stuff>
  </ApparelDef>

  <!-- Draw only for the specified postures -->
  <Posture>
    <drawnStanding>false</drawnStanding>
    <drawnLaying>false</drawnLaying>
    <drawnInBed>false</drawnInBed>
  </Posture>

  <!-- Draw only if the linked body part's health is at or below the specified threshold -->
  <!-- values are a fraction of total health, i.e. 0.0~1.0 -->
  <Damage>1.0</Damage>

  <!-- Draw only for the specified LifeStageDef -->
  <Age>HumanlikeAdult</Age>

  <!-- Draw only if the specified hediff is present -->
  <!-- Hediffs will only be checked on the last resolved BodyPart -->
  <Hediff>BionicSpine</Hediff>
  <Hediff>Burn</Hediff>
  <Severity>0.5</Severity>

  <!-- Draw only if the pawn has the specified BackstoryDef -->
  <Backstory>AlienHulk</Backstory>

  <!-- Draw only for the specified gender -->
  <Gender>Male</Gender>
  <Gender>Female</Gender>

  <!-- Draw only if the pawn has the specified TraitDef -->
  <Trait>Psychopath</Trait>

  <!-- Draw only if the pawn has the specified BodyTypeDef -->
  <BodyType>Hulk</BodyType>

  <!-- Draw only if the pawn has the specified HeadTypeDef -->
  <HeadType>Male_AverageNormal</HeadType>

  <!-- Draw only if the pawn has the specified GeneDef -->
  <Gene>Robust</Gene>

  <!-- Draw only if the pawn is of the specified race ThingDef -->
  <!-- Useful for Universal BodyAddons -->
  <Race>MyAlienRace</Race>

  <!-- Draw only for the specified MutantDef -->
  <!-- speculative feature, actual defNames from Anomaly are currently unknown -->
  <Mutant>Shambler</Mutant>

  <!-- Draw only for the specified CreepJoinerFormKindDef -->
  <!-- speculative feature, actual usage in Anomaly is currently unknown -->
  <CreepJoinerFormKind>???</CreepJoinerFormKind>
  
</conditions>
```

새 조건 시스템에는 "and"와 "or" 관계를 정의하는 논리 노드도 있습니다.

```xml
<conditions>
  <BodyPart>
    <bodyPartLabel>tail</bodyPartLabel>
  </BodyPart>
  <Or>
    <ApparelDef>Apparel_PowerArmor</ApparelDef>
    <Moving>true</Moving>
  </Or>
</conditions>
```

Extension Graphics도 새 구문으로 바뀌었지만, 당분간은 이전 구문도 읽을 수 있습니다. 다만 향후 업데이트에서 하위 호환성이 제거될 예정이므로 가능한 빨리 갱신하는 것이 좋습니다.
```xml
<extendedGraphics>
  <Hediff For="BionicTail">Path/To/Texture</Hediff>
  <Backstory For="AlienMutant">Path/To/Texture</Backstory>
  <Age For="HumanlikeChild">Path/To/Texture</Age>
  <Damage For="0.5">Path/To/Texture</Damage>
  <Gender For="Male">Path/To/Texture</Gender>
  <Trait For="Pyromaniac">Path/To/Texture</Trait>
  <BodyType For="Fat">Path/To/Texture</BodyType>
  <HeadType For="Female_AveragePointy">Path/To/Texture</HeadType>
  <Gene For="Robust">Path/To/Texture</Gene>
  <Race For="MyAlienRace">Path/To/Texture</Race><!-- for universal bodyaddons -->
</extendedGraphics>

<extendedGraphics>
  <BodyType For="Hulk">
    <path>Path/To/Texture</path>
    <extendedGraphics>
      <HeadType For="Male_AverageNormal">Path/To/Texture</HeadType>
    </extendedGraphics>
   </BodyType>
</extendedGraphics>
```

머리에 붙는 BodyAddon(예: 귀, 뿔)은 1.5에서 올바르게 그려지려면 이제 **반드시** ```<alignWithHead>true</alignWithHead>```를 사용해야 합니다. 이 설정이 없으면 몸이 숨겨질 때마다(예: 폰이 침대에 누워 있을 때) 함께 숨겨집니다.

아래는 새 `conditions`와 `extensionGraphics` 구문을 모두 사용한 실제 작동 예시입니다. 여기서는 Eccentric Tech - Cosmetic Modifications의 Universal BodyAddon을 예로 듭니다.

```xml
<!-- left ears -->
<li>
  <name>cosmetic left ear (hair-colored)</name>
  <userCustomizable>false</userCustomizable>
  <path>Addons/Eccentric/Ears/None</path>
  <inFrontOfBody>true</inFrontOfBody>
  <colorChannel>hair</colorChannel>
  <alignWithHead>true</alignWithHead>
  <drawSize>0.96</drawSize>
  <scaleWithPawnDrawsize>true</scaleWithPawnDrawsize>
  <conditions>
    <BodyPart>
      <bodyPart>EccentricCosmetics_SideCrown</bodyPart>
      <bodyPartLabel>left crown</bodyPartLabel>
    </BodyPart>
  </conditions>
  <extendedGraphics>
    <Hediff For="Eccentric_Hediff_Ears_Cat">Addons/Eccentric/Ears/Feline/CatLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_AmericanCurl">Addons/Eccentric/Ears/Feline/AmericanCurlLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_MaineCoon">Addons/Eccentric/Ears/Feline/MaineCoonLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_ScottishFold">Addons/Eccentric/Ears/Feline/ScottishFoldLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Siamese">Addons/Eccentric/Ears/Feline/SiameseLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_FoxGray">Addons/Eccentric/Ears/Canine/FoxLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Fox">Addons/Eccentric/Ears/Canine/RedFoxLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Labrador">Addons/Eccentric/Ears/Canine/LabradorLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Shepherd">Addons/Eccentric/Ears/Canine/ShepherdLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Terrier">Addons/Eccentric/Ears/Canine/TerrierLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Wolf">Addons/Eccentric/Ears/Canine/WolfLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_BlackBear">Addons/Eccentric/Ears/Misc/BlackBearLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_BrownBear">Addons/Eccentric/Ears/Misc/BrownBearLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Mouse">Addons/Eccentric/Ears/Misc/MouseLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Rabbit">Addons/Eccentric/Ears/Misc/RabbitLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_SquirrelGray">Addons/Eccentric/Ears/Misc/SquirrelGrayLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_SquirrelRed">Addons/Eccentric/Ears/Misc/SquirrelRedLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Ears_Horse">Addons/Eccentric/Ears/Misc/HorseLeft</Hediff>
    <Hediff For="Eccentric_Hediff_Horn_GreatHornedOwl">Addons/Eccentric/Horns/Double/GreatHornedOwlLeft</Hediff>
  </extendedGraphics>
  <offsets>
    <south>
      <layerOffset>-0.270</layerOffset>
    </south>
    <north>
      <layerOffset>-0.330</layerOffset>
    </north>
    <east>
      <layerOffset>-0.330</layerOffset>
    </east>
    <west>
      <layerOffset>-0.270</layerOffset>
    </west>
  </offsets>
</li>
```
