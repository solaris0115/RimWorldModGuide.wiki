이 문서는 1.3에서 1.4로 종족 모드를 업데이트하는 모더를 위해, 바닐라 RimWorld의 변경점과 Biotech DLC 호환성 기능을 정리한 가이드입니다. HAR에 직접 관련된 정보는 RimWorld 1.4용 새 모드 기준으로 각 위키 문서에 정리되어 있어야 합니다. 질문이 있거나, 문서 내용이 맞지 않거나, 빠진 부분을 발견했다면 [Alien Races 디스코드](http://discord.gg/XMCRj46)에 알려 주세요.

현재 라이브 버전의 HAR는 1.4 및 Biotech 호환에 필요한 주요 구성 요소가 모두 반영되어 있으므로, 종족 모드 업데이트에는 이 버전을 사용하는 것이 좋습니다: **[Humanoid Alien Races - Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=839005762)**

RimWorld 1.4용 HAR 개발 버전은 여기에서 받을 수 있습니다: **[Humanoid Alien Races ~ Dev](https://steamcommunity.com/sharedfiles/filedetails/?id=2640710953)** - 이 버전은 라이브 HAR와 다른 `packageId`를 사용하므로, 모드가 누락된 의존성 오류를 낼 수 있습니다. 이는 정상이며 무시해도 됩니다. 다만 둘을 동시에 로드하면 게임이 망가집니다.

# RimWorld v1.4 변경점

## `BackstoryDef`

이제 `BackstoryDef`는 바닐라 Def 타입이며, 바닐라 뒷이야기도 다른 XML과 마찬가지로 Def로 저장됩니다. 다만 바닐라 기능은 HAR 뒷이야기보다 더 단순하므로, HAR의 뒷이야기인 `AlienRace.BackstoryDef`는 이제 바닐라 `BackstoryDef`의 하위 클래스인 `AlienRace.AlienBackstoryDef`로 바뀌었습니다. 차이점은 다음과 같습니다.

* `baseDescription`는 이제 `baseDesc`입니다.
* `forcedTraits`는 이제 바닐라 필드가 되었고 확률 값을 허용하지 않습니다. 확률 기능이 포함된 HAR 필드는 이제 `forcedTraitsChance`입니다.
* `disallowedTraits` 역시 이제 바닐라 필드가 되었고 확률 값을 허용하지 않습니다. 확률 기능이 포함된 HAR 필드는 이제 `disallowedTraitsChance`입니다.
* `skillGains`는 이제 바닐라 `Dictionary`이므로 `defName`과 `amount` 대신 `key`와 `value`를 사용합니다. 이 키를 바꾸지 않으면 Dictionary 관련 빨간 오류가 대량으로 발생합니다.
* 바닐라 `BackstoryDef`에는 `shuffleable` 필드가 있습니다. `false`로 두면 무작위 선택되지 않으며 `SolidBio` 항목에서만 사용할 수 있습니다. 모든 backer pawn용 뒷이야기는 이 값이 `false`입니다.
* 바닐라 `BackstoryDef`에는 `possessions` 필드도 있습니다. 여기에 아이템을 넣으면 새 게임 시작 시 이 폰이 시작 식민지 주민으로 선택되었을 때 시작 자원에 추가됩니다. 단, 폰 생성 과정에서 기존 중독용 인벤토리 아이템, 아기용 이유식, hemophage용 hemogen 같은 더 우선순위가 높은 항목이 있으면 그것들이 먼저 적용됩니다.

아래는 1.4에 맞게 변환한 뒷이야기 예시입니다.

```xml
<!-- Sun caste engineer -->
<AlienRace.AlienBackstoryDef>
  <defName>Heruan_Adulthood_Engineer</defName>
  <slot>Adulthood</slot>
  <title>Sun caste engineer</title>
  <titleShort>engineer</titleShort>
  <baseDesc>[PAWN_nameDef] served as a ship engineer for the Expedition.
    [PAWN_pronoun] was adept at the operation and maintenance of ship systems
    as well as the maintenance of tools of the trade.</baseDesc>
  <skillGains>
    <li>
      <key>Construction</key>
      <value>3</value>
    </li>
    <li>
      <key>Crafting</key>
      <value>3</value>
    </li>
    <li>
      <key>Medicine</key>
      <value>-1</value>
    </li>
  </skillGains>
  <forcedTraitsChance>
    <li>
      <defName>Industriousness</defName>
      <degree>1</degree>
      <chance>50</chance>
    </li>
  </forcedTraitsChance>
  <spawnCategories>
    <li>Heruan</li>
    <li>Heruan_Adulthood</li>
    <li>Heruan_SunAdulthood</li>
  </spawnCategories>
  <bodyTypeMale>Male</bodyTypeMale>
  <bodyTypeFemale>Female</bodyTypeFemale>
</AlienRace.AlienBackstoryDef>
```

## Crown Type

이제 바닐라에는 `Defs\HeadTypeDefs` 아래에 `crowntype`와 연결된 `HeadTypeDef`가 존재합니다. 예전에는 단순 문자열이었지만, 이제는 성별 필드와 텍스처 경로 필드를 가진 정식 Def가 되었습니다. 따라서 커스텀 crowntype을 쓰려면 새 `HeadTypeDef`가 필요합니다. `<aliencrowntypes>` 태그도 이제 `<headTypes>`로 바뀌었으며, `HumanRace`의 기본값은 다음과 같습니다.

```xml
<alienPartGenerator>
  <headTypes>
    <li>Male_AverageNormal</li>
    <li>Male_AverageWide</li>
    <li>Male_AveragePointy</li>
    <li>Male_NarrowNormal</li>
    <li>Male_NarrowPointy</li>
    <li>Male_NarrowWide</li>
    <li>Female_AverageNormal</li>
    <li>Female_AverageWide</li>
    <li>Female_AveragePointy</li>
    <li>Female_NarrowNormal</li>
    <li>Female_NarrowPointy</li>
    <li>Female_NarrowWide</li>
  </headTypes>
</alienPartGenerator>
```

**참고**: 바닐라 `HeadTypeDef`의 `defName`과 파일명은 서로 정확히 일치하지 않습니다. 예를 들어 `Male_AverageNormal` Def가 사용하는 텍스처 파일명은 `Male_Average_Normal.png`입니다.

BodyAddon 안에서 `crownTypes` 오프셋을 사용하고 있었다면, 그 필드도 `headTypes`로 바뀌었습니다. 커스텀 머리 타입을 1.4로 업데이트하는 방법은 세 가지가 있습니다.

### 바닐라 HeadTypeDef 사용하기 (새 모드에 권장)

예전부터 바닐라 crowntype 이름과 선택적인 Graphic Paths override만 사용하고 있었다면, 기존 `crowntypes`를 새 `HeadTypeDef`의 `defName`으로 바꾸는 것만으로 충분할 가능성이 큽니다. 이 방식이 커스텀 머리를 구현하는 가장 단순한 방법이며, 커스텀 머리 텍스처가 한두 개 정도라면 특히 적합합니다. 머리 텍스처가 여러 장이어도 variant 텍스처를 함께 사용할 수 있다는 점도 기억해 두세요.

`alienPartGenerator`:
```xml
<headTypes Inherit="False">
  <li>Male_AverageNormal</li>
  <li>Female_AverageNormal</li>
</headTypes>
```

Textures:
```
Textures/Path/To/Custom/Textures/Male_Average_Normal_east.png
Textures/Path/To/Custom/Textures/Male_Average_Normal_north.png
Textures/Path/To/Custom/Textures/Male_Average_Normal_south.png
Textures/Path/To/Custom/Textures/Female_Average_Normal_east.png
Textures/Path/To/Custom/Textures/Female_Average_Normal_north.png
Textures/Path/To/Custom/Textures/Female_Average_Normal_south.png
```

`graphicPaths`:
```xml
<graphicPaths>
  <head>Path/To/Custom/Textures/</head>
</graphicPaths>
```

### [[확장 그래픽|Extension-Graphics]] Override 사용하기

예전에 바닐라가 아닌 `crowntypes`를 사용했고, 텍스처 파일명도 그대로 유지하고 싶다면 새 [[확장 그래픽|Extension-Graphics]] 시스템으로 대체 텍스처를 지정할 수 있습니다.

`alienPartGenerator`:
```xml
<headTypes Inherit="False">
  <li>Male_AverageNormal</li>
  <li>Female_AverageNormal</li>
</headTypes>
```

Textures:
```
Textures/Path/To/Custom/Textures/Male_Custom_east.png
Textures/Path/To/Custom/Textures/Male_Custom_north.png
Textures/Path/To/Custom/Textures/Male_Custom_south.png
Textures/Path/To/Custom/Textures/Female_Custom_east.png
Textures/Path/To/Custom/Textures/Female_Custom_north.png
Textures/Path/To/Custom/Textures/Female_Custom_south.png
```

`graphicPaths`:
```xml
<graphicPaths>
  <head>
    <path>Path/To/Custom/Textures/</path>
    <headtypeGraphics>
      <Male_AverageNormal>Path/To/Custom/Textures/Male_Custom</Male_AverageNormal>
      <Female_AverageNormal>Path/To/Custom/Textures/Female_Custom</Female_AverageNormal>
    </headtypeGraphics>
  </head>
</graphicPaths>
```

이 시스템을 사용하면 무성별 머리도 재현할 수 있습니다.
```xml
<graphicPaths>
  <head>
    <path>Path/To/Custom/Textures/</path>
    <headtypeGraphics>
      <li>
        <headType>Male_AverageNormal</headType>
        <genderGraphics>
          <Male>Path/To/Custom/Textures/Ungendered_Custom</Male>
          <Female>Path/To/Custom/Textures/Ungendered_Custom</Female>
        </genderGraphics>
      </li>
    </headtypeGraphics>
  </head>
</graphicPaths>
```

### 커스텀 HeadType

마지막으로 커스텀 `HeadTypeDef` 항목을 직접 만드는 방법도 있습니다. 이 방식은 무성별 머리를 만들 때 특히 편합니다. 다만 `HeadTypeDef` 안에 커스텀 경로를 지정하더라도, 기본 `Graphic Paths` 값이 다시 바닐라 경로를 가리키기 때문에 실제로 올바르게 적용되려면 [[그래픽 경로|Graphic-Paths]] override도 함께 넣어야 합니다.

`alienPartGenerator`:
```xml
<headTypes Inherit="False">
  <li>MyRace_Custom</li>
</headTypes>
```

`HeadTypeDef`:
```xml
<HeadTypeDef ParentName="AverageBase">
  <defName>MyRace_Custom</defName>
  <graphicPath>Path/To/Custom/Textures/Ungendered_Custom</graphicPath>
  <gender>None</gender>
</HeadTypeDef>
```

Textures:
```
Textures/Path/To/Custom/Textures/Ungendered_Custom_east.png
Textures/Path/To/Custom/Textures/Ungendered_Custom_north.png
Textures/Path/To/Custom/Textures/Ungendered_Custom_south.png
```

## `FactionDef`

`FactionDef`에는 더 이상 `geneticVariance`나 `centralMelanin` 필드가 없습니다. 이제는 `melaninRange` 필드로 대체되었습니다.

예전에는 `geneticVariance` 기본값이 `1f`, `centralMelanin` 기본값이 `0.5f`였고, 둘 다 코드에서 `0~1` 범위로 clamp되었습니다. 즉 기본 `centralMelanin` 값 기준으로는 `geneticVariance`를 `0.5f`보다 크게 줘도 사실상 의미가 없는 경우가 있었습니다. 새 `melaninRange`는 인간 기준 기본값이 `0~1`이며, 피부색 범위를 더 직접적으로 제어할 수 있습니다.

## `PawnKindDef`

`PawnKindDef`에는 더 이상 `baseRecruitDifficulty` 필드가 없습니다. 살펴보면 1.3에서는 필수값처럼 보였지만 실제 실행 코드에서는 사용되지 않았기 때문에 안전하게 삭제해도 됩니다.

## `TraderKindDef`

`StockGenerator_WeaponsRanged`, `StockGenerator_WeaponsMelee`, `StockGenerator_Clothes`, `StockGenerator_Art`는 더 이상 존재하지 않으며, 바닐라에서는 이제 `StockGenerator_MarketValue`를 사용합니다. 커스텀 상인을 만들었다면 새 사용 방식은 `Defs/TraderKindDefs` 아래 바닐라 Def를 참고하세요.

`TraderKinds_Caravan_Outlander.xml`의 직접 비교는 [여기](https://www.diffchecker.com/CjoXq8Ib)에서 볼 수 있습니다.

## `StatDef`

`ToxicSensitivity`는 더 이상 존재하지 않습니다. 이제 `ToxicResistance`와 `ToxicEnvironmentResistance`로 대체되었습니다. 전자는 예전의 `ToxicSensitivity`와 같은 역할이지만 값이 반대로 바뀌었으며, 인간 기본값은 `0f`, `1f`면 모든 독성 효과에 면역이 됩니다. 후자는 toxic fallout, rot stink, tox gas(Biotech) 같은 외부 환경 효과에만 적용되며 보통 의류용으로 설계된 값입니다. 반면 전자는 주입된 독을 포함한 전반적인 독소와 해로운 물질에 대한 완전 저항을 의미합니다.

두 값은 곱연산으로 누적된다는 점에 주의하세요. 예를 들어 폰이 `0.5 ToxicResistance`와 `0.5 ToxicEnvironmentResistance`를 모두 가지면, toxic fallout 같은 환경 효과로부터 받는 축적량이나 피해가 75% 줄어듭니다. 둘 중 어느 하나라도 `1f`면 완전 면역입니다.

또한 가스 마스크처럼 동작해야 하는 의류를 만들고 있다면, tox gas에는 눈과 폐가 가스에 노출되었을 때의 물리적 자극을 표현하는 별도 Hediff가 있다는 점도 알아두세요. 이를 막으려면 의류에 `immuneToToxGasExposure` 태그가 필요합니다.

```xml
<ThingDef>
  <apparel>
    <immuneToToxGasExposure>true</immuneToToxGasExposure>
  </apparel>
</ThingDef>
```

## `SoundDef`

`AudioGrain_Folder`는 이제 말 그대로 전체 폴더를 가리킬 때만 올바르게 동작하도록 "수정"되었으며, 해당 폴더 안의 사운드 클립을 무작위로 사용합니다. 예전에는 실수로 `AudioGrain_Folder`를 단일 클립에 연결해도 동작했지만, 이는 의도된 사용법이 아니었습니다. 단일 클립에는 아래처럼 `AudioGrain_Clip`을 사용해야 합니다.

```xml
<SoundDef>
  <defName>Interact_Grenade</defName>  
  <context>MapOnly</context>   
  <maxSimultaneous>1</maxSimultaneous>  
  <subSounds>
    <li>
      <grains>
        <li Class="AudioGrain_Clip">
          <clipPath>Weapon/GrenadePin</clipPath>
        </li>
      </grains>      
      <volumeRange>23.91304~23.91304</volumeRange>      
      <pitchRange>0.9576087~1.084783</pitchRange>
    </li>
  </subSounds>
</SoundDef>
```

# HAR 프레임워크 업데이트

업데이트: 작성 시점 기준으로 제노타입 및 유전자 제한 기능은 이제 Humanoid Alien Races 라이브 버전에도 포함되어 있으며, [[종족 제한|Race-Restriction]] 문서에 정리되어 있습니다.

추가적인 번식 및 아동 호환성 기능은 [[일반 설정|General-Settings]] 문서를 참고하세요.

## `AlienRace.ThingDef_AlienRace`

### 일반 설정

`<useGenderedHeads>`와 `<useGenderedBodies>`는 더 이상 존재하지 않으며,
Biotech의 번식 및 아동 기능을 지원하기 위한 새 필드가 여러 개 추가되었습니다.

자세한 내용은 [[일반 설정|General-Settings]]을 참고하세요.

### 신체 애드온
`<bodyPart>`는 이제 `BodyPartDef`의 `defName`을 요구하는 `<bodyPart>`와,
`label` 태그를 대상으로 하는 `<bodyPartLabel>`로 분리되었습니다.
둘을 동시에 사용해 특정 `label`을 가진 `BodyPartDef`를 지정할 수도 있습니다.

유전자 기반 BodyAddon을 위해 `<geneRequirement>`가 추가되었습니다.

이제 [[확장 그래픽|Extension-Graphics]]도 BodyAddon에 사용할 수 있습니다.

### 그래픽 경로

`<graphicPaths>`는 더 이상 리스트가 아니라 단일 노드입니다. 또한 이제 [[확장 그래픽|Extension-Graphics]]도 지원합니다.

자세한 내용은 [[그래픽 경로|Graphic-Paths]]를 참고하세요.

## Body Type

`alienPartGenerator` 안의 `alienbodytypes`는 `bodyTypes`로 이름이 바뀌었습니다.

## Biotech / 아동 호환성

Biotech의 아동과 아기는 축소된 몸체 그래픽을 쓰지 않고, 전용 `BodyTypeDef` 두 개를 사용합니다. 아래처럼 조건부 지원을 넣을 수 있습니다.

```xml
<bodyTypes>
  <li>...</li>
  <li MayRequire="Ludeon.RimWorld.Biotech">Baby</li>
  <li MayRequire="Ludeon.RimWorld.Biotech">Child</li>
</bodyTypes>
```

인간용 `LifeStageDef`도 바뀌었습니다. 이제 `HumanlikeToddler` Def는 없고, 대신 Biotech 전용 `HumanlikePreTeenager` Def가 생겼습니다. 커스텀 LifeStage를 사용한다면 이 변경점을 꼭 확인해야 합니다. 또한 이제 `LifeStageDef`에는 Biotech 로드 여부에 따라 활성화되는 `workerClass` 필드도 있으며, 폰 생성 시와 생애 단계 변경 시 여러 동작을 제어합니다.

```xml
  <LifeStageDef ParentName="HumanlikeAdolescent">
    <defName>HumanlikeTeenager</defName>
    <label>teenager</label>
    <workerClass MayRequire="Ludeon.RimWorld.Biotech">LifeStageWorker_HumanlikeAdult</workerClass>
    <!-- ... -->
  </LifeStageDef>
```

종족의 나이 생성 곡선도 아기와 아동이 나오도록 조정해야 합니다. 이는 조건부로도 처리할 수 있으며, 새 인간 `ageGenerationCurve`는 다음과 같습니다.

```xml
<ageGenerationCurve>
  <points>
    <li MayRequire="Ludeon.RimWorld.Biotech">(0,0)</li>
    <li MayRequire="Ludeon.RimWorld.Biotech">(0.001,43)</li>
    <li MayRequire="Ludeon.RimWorld.Biotech">(8,86)</li>
    <li MayRequire="Ludeon.RimWorld.Biotech">(12.5,118)</li>  <!-- Exclude 12.5-13 years to avoid spawning pawns who are very close to becoming adults -->  
    <li MayRequire="Ludeon.RimWorld.Biotech">(12.51,0)</li>  
    <li MayRequire="Ludeon.RimWorld.Biotech">(13,0)</li>      
    <li MayRequire="Ludeon.RimWorld.Biotech">(13.001,122)</li><!-- End exclude -->
    <li MayRequire="Ludeon.RimWorld.Biotech">(13.999,130)</li>
    <li>(14,0)</li>
    <li MayRequire="Ludeon.RimWorld.Biotech">(14.001,130)</li>
    <li>(16,100)</li>
    <li>(50,100)</li>
    <li>(60,30)</li>
    <li>(70,18)</li>
    <li>(80,10)</li>
    <li>(90,3)</li>
    <li>(100,0)</li>
  </points>
</ageGenerationCurve>
```

마지막으로 인간의 임신 기간은 1.3 이하의 <code>30</code>일에서 1.4의 <code>18</code>일로 바뀌었습니다. 종족의 임신 기간을 인간 기준값에 맞춰 조정해 두었다면, 이 값도 업데이트하지 않으면 비정상적으로 긴 임신 기간이 될 수 있습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <race>
    <gestationPeriodDays>18</gestationPeriodDays>
  </race>
</AlienRace.ThingDef_AlienRace>
```

**추가 설정** (이제 라이브 버전에서도 사용 가능)

번식 및 아동 호환성과 관련된 추가 설정은 [[일반 설정|General-Settings]]과 [[종족 제한|Race-Restriction]]에서 찾을 수 있습니다.

## 제노타입과 GeneDef

**이제 라이브 버전에서도 사용 가능:**
`GeneDef` 사용을 제한하는 필드가 [[종족 제한|Race-Restriction]]에 추가되었습니다.
자세한 내용은 Race Restriction 문서를 참고하세요.

유전자 요구 조건 옵션도 [[신체 애드온|Body-Addons]]에 추가되었고,
유전자별 대체 그래픽도 [[확장 그래픽|Extension-Graphics]]에 추가되었습니다.
