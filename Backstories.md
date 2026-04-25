RimWorld 1.4부터 `BackstoryDef`는 바닐라 Def 타입이 되었습니다. `AlienBackstoryDef`는 바닐라 `BackstoryDef` 위에 몇 가지 추가 옵션을 더 제공하지만, 외계 종족은 둘 중 어느 쪽이든 사용할 수 있습니다.

**RimWorld 1.4로 업데이트하는 모더를 위한 참고**: HAR의 `BackstoryDef`는 <code>AlienRace.BackstoryDef</code>에서 <code>AlienRace.AlienBackstoryDef</code>로 이름이 바뀌었습니다. 기존 `BackstoryDef` 이름을 바꾸지 않으면 RimWorld XML 로더가 이를 조용히 무시해 버리며, 폰이 유효한 뒷이야기를 찾지 못할 때까지 문제를 알아채기 어렵습니다.
**또한**, 새 바닐라 `BackstoryDef`와 겹치거나 충돌하는 필드가 많아서 이름이 바뀐 항목도 많으니, 각 필드가 올바른지 꼭 확인하세요.

## 커스텀 뒷이야기 사용하기

종족이 커스텀 뒷이야기 카테고리를 사용하게 하려면, 해당 태그를 `FactionDef`나 `PawnKindDef` 안에 지정해야 합니다.

`FactionDef`에 backstory filter를 지정하면, 그 세력의 모든 구성원이 그 필터를 사용하게 됩니다. 종족 구성원이 아니어도 예외는 없습니다.

```xml
<FactionDef>
  <defName>MyRace_CustomFaction</defName>
  <!-- many, many fields omitted -->
  
  <backstoryFilters>
    <li>
      <categories>
        <li>MyRace_BackstoryCategoryName</li>
        <li>MyRace_AlternateBackstories</li>
      </categories>
    </li>
  </backstoryFilters>
</FactionDef>
```

`PawnKindDef`의 <code>backstoryFilters</code> 필드에 지정하면, 해당 내용이 `FactionDef`의 backstory filter 뒤에 추가됩니다.

```xml
<PawnKindDef>
  <defName>MyRace_ExampleKind</defName>
  <label>colonist</label>
  <race>MyRaceDefName</race>
  <defaultFactionType>MyRace_CustomFaction</defaultFactionType>
  <backstoryFilters>
    <li>
      <categories>
        <li>MyRace_SpecificBackstorySubset</li>
      </categories>
    </li>
  </backstoryFilters>
</PawnKindDef>
```

`PawnKindDef`의 <code>backstoryFiltersOverride</code> 필드에 지정하면, `FactionDef`에서 상속받은 backstory filter를 완전히 덮어씁니다.

이 방식은 [[종족 설정|Race-Settings]]을 사용해 바닐라 `ScenarioDef`에 플레이어 식민지 주민 `PawnKind`를 주입할 때, 혹은 혼합 종족 세력을 사용하면서 특정 종족 구성원에게만 뒷이야기를 제한하고 싶을 때 특히 권장됩니다.

```xml
<PawnKindDef>
  <defName>MyRace_ExampleKind</defName>
  <label>colonist</label>
  <race>MyRaceDefName</race>
  <defaultFactionType>MyRace_CustomFaction</defaultFactionType>
  <backstoryFiltersOverride>
    <li>
      <categories>
        <li>MyRace_BackstoryCategoryName</li>
      </categories>
    </li>
  </backstoryFiltersOverride>
</PawnKindDef>
```

**참고**: backstory category 태그는 전역적으로 사용되는 임의 문자열이므로, `defName`처럼 고유성을 위해 접두사를 붙이는 것을 강력히 권장합니다.

## 커스텀 뒷이야기 만들기

개별 뒷이야기는 각각의 <code>AlienRace.AlienBackstoryDef</code> Def로 만듭니다. 이 클래스는 바닐라 <code>BackstoryDef</code>의 하위 클래스이므로, 바닐라 쪽 필드도 많이 상속받습니다.

```xml
<AlienRace.AlienBackstoryDef>
  <!-- backstory fields go here -->
</AlienRace.AlienBackstoryDef>
```

### 바닐라 <code>BackstoryDef</code> 필드

아래 필드들은 바닐라 <code>BackstoryDef</code>에서 상속되는 항목입니다.

<table>
<thead>
<tr><th align="left">필드</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<identifier>DO_NOT_USE</identifier>
```
</td>
<td>
<strong>경고</strong>: 이 필드는 1.4 이전 버전과의 호환성을 위해 남아 있는 바닐라 필드입니다.
HAR가 자동으로 <code>defName</code>을 여기에 채워 넣으므로, 새 뒷이야기에서는 직접 사용하면 <strong>안 됩니다</strong>.
</td></tr>
<tr><td>

```xml
<defName>MyRace_MyCustomBackstory</defName>
```
</td>
<td>
뒷이야기의 고유 식별자입니다. 다른 모든 <code>defName</code>과 마찬가지로 모든 모드 전체에서 고유해야 하므로, 종족명이나 모드명 같은 고유 문자열을 접두사로 붙이는 것을 강력히 권장합니다.
</td></tr>
<tr><td>

```xml
<slot>Adulthood</slot>
```
</td>
<td>
(기본값: <code>Childhood</code>)
이 뒷이야기가 <code>Childhood</code>인지 <code>Adulthood</code>인지 결정합니다.
이 필드에서 허용되는 값은 이 둘뿐입니다.
</td></tr>
<tr><td>

```xml
<title>alien hero</title>
```
</td>
<td>
(필수) 이 뒷이야기의 전체 이름입니다. 고유명사가 아니라면 소문자로 두는 편이 좋습니다. 게임의 grammar resolver가 필요할 때 자동으로 대문자 처리해 주기 때문입니다.
</td></tr>
<tr><td>

```xml
<titleShort>hero</titleShort>
```
</td>
<td>
(필수) 이 뒷이야기의 짧은 이름입니다. 자세히 보기 창처럼 긴 이름이 들어가기 어려운 곳에서 사용됩니다. 짧게 들어가기만 한다면 일반 <code>title</code>과 꼭 다를 필요는 없습니다.
</td></tr>
<tr><td>

```xml
<titleFemale>alien heroine</titleFemale>
```
</td>
<td>
(선택 사항) 지정하면, 이 뒷이야기를 가진 여성 폰에게는 이 대체 제목이 사용됩니다.
</td></tr>
<tr><td>

```xml
<titleShortFemale>heroine</titleShortFemale>
```
</td>
<td>
(선택 사항) 지정하면, 이 뒷이야기를 가진 여성 폰에게는 이 대체 짧은 제목이 사용됩니다.
</td></tr>
<tr><td>

```xml
<description>[PAWN_nameDef] was a hero to [PAWN_possessive] people.
[PAWN_pronoun] carried [PAWN_objective]self with dignity and
confidence but often let [PAWN_possessive] accomplishments
get to [PAWN_possessive] head.</description>
```
</td>
<td>
<strong>RimWorld 1.5+</strong> - 1.5부터 `BackstoryDef`는 표준 <code>description</code> 필드를 사용합니다. RimWorld 1.4 이하에서는 대신 <code>baseDesc</code>를 사용해야 합니다.<br/><br/>

뒷이야기의 전체 설명을 설정합니다. 특정 문자열 토큰을 사용해 폰별로 설명을 커스터마이즈할 수도 있습니다.

<code>[PAWN_nameDef]</code> - The short name of the pawn, i.e. its first name.<br/>
<code>[PAWN_pronoun]</code> - he/she<br/>
<code>[PAWN_possessive]</code> - his/her<br/>
<code>[PAWN_objective]</code> - him/her

이 문자열들은 필요할 때 grammar resolver가 자동으로 적절히 대문자 처리합니다.
</td></tr>
<tr><td>

**RimWorld 1.5+**:
```xml
<skillGains>
  <Social>4</Social>
  <Shooting>3</Shooting>
  <Melee>2</Melee>
  <Plants>-2</Plants>
</skillGains>
```

**RimWorld 1.4 and earlier**:
```xml
<skillGains>
  <li><key>Social</key><value>4</value></li>
  <li><key>Shooting</key><value>3</value></li>
  <li><key>Melee</key><value>2</value></li>
  <li><key>Plants</key><value>-2</value></li>
</skillGains>
```
</td>
<td>
(선택 사항) 이 뒷이야기의 스킬 보너스와 페널티를 설정합니다. 구문을 예전 방식과 새 방식 사이에서 쉽게 바꾸는 방법은 [[RimWorld 1.5 마이그레이션 가이드|RimWorld-1.5-Migration]]를 참고하세요.
</td></tr>
<tr><td>

```xml
<workDisables>ManualDumb,PlantWork</workDisables>
```
</td>
<td>
(선택 사항, 기본값: <code>None</code>) 이 뒷이야기를 가진 폰이 수행할 수 없게 되는 작업 유형을 정합니다.

이 필드에서 사용할 수 있는 값은 다음과 같습니다.
<code>None</code> (Default),
<code>ManualDumb</code>,
<code>ManualSkilled</code>,
<code>Violent</code>,
<code>Caring</code>,
<code>Social</code>,
<code>Commoner</code>,
<code>Intellectual</code>,
<code>Animals</code>,
<code>Artistic</code>,
<code>Crafting</code>,
<code>Firefighting</code>,
<code>Cleaning</code>,
<code>Hauling</code>,
<code>PlantWork</code>,
<code>Mining</code>,
<code>Hunting</code>,
<code>Constructing</code>,
<code>Shooting</code>,
<code>AllWork</code>
</td></tr>
<tr><td>

```xml
<requiredWorkTags>Violent</requiredWorkTags>
```
</td>
<td>
(선택 사항, 기본값: <code>None</code>) 이 뒷이야기에 필요한 작업 태그를 설정합니다.
`Adulthood` 뒷이야기에 적용하면, 지정한 작업 유형을 비활성화하지 않은 `Childhood` 뒷이야기와만 짝지어지게 됩니다.
</td></tr>
<tr><td>

```xml
<spawnCategories>
  <li>MyRace_GeneralBackstories</li>
  <li>MyRace_EliteBackstories</li>
</spawnCategories>
```
</td>
<td>
(선택 사항) 이 뒷이야기의 spawn category 태그를 설정합니다.
이 값이 실제로 어떻게 쓰이는지는 위의 "커스텀 뒷이야기 사용하기" 섹션을 참고하세요.

<strong>경고</strong>: spawn category는 전역 범위의 임의 문자열이므로, <code>defName</code>처럼 고유한 접두사를 붙이는 것을 강력히 권장합니다.
</td></tr>
<tr><td>

```xml
<bodyTypeMale>Male</bodyTypeMale>
<bodyTypeFemale>Female</bodyTypeFemale>
<bodyTypeGlobal>Thin</bodyTypeGlobal>
```
</td>
<td>
(선택 사항) 이 뒷이야기에 대한 `BodyTypeDef` override를 설정합니다. 상황에 따라 <code>bodyTypeMale</code>과 <code>bodyTypeFemale</code>가 <code>bodyTypeGlobal</code>보다 우선합니다. `Adulthood` 뒷이야기에서만 작동합니다.
</td></tr>
<tr><td>

```xml
<forcedTraits>
  <Tough>0</Tough>
  <NaturalMood>1</NaturalMood>
</forcedTraits>
```
</td>
<td>
(선택 사항) 이 뒷이야기를 가진 폰에게 강제 특성을 부여합니다. 스펙트럼 특성은 degree 값을 적어야 하고, 비스펙트럼 특성은 <code>0</code>을 사용합니다.

<strong>참고</strong>: 강제 특성은 폰 종족의 특성 개수 제한을 넘어설 수 있습니다. 게임은 강제 특성 때문에 제한에 도달하거나 초과했을 경우, 무작위 특성만 더 이상 추가하지 않습니다.
</td></tr>
<tr><td>

```xml
<disallowedTraits>
  <Psychopath>0</Psychopath>
  <Nerves>-1</Nerves>
  <Nerves>-2</Nerves>
</disallowedTraits>
```
</td>
<td>
(선택 사항) 이 뒷이야기를 가진 폰에게 무작위 생성될 수 없는 특성을 설정합니다.
스펙트럼 특성은 degree 값을 적어야 하고, 비스펙트럼 특성은 <code>0</code>을 사용합니다.
</td></tr>
<tr><td>

```xml
<nameMaker>MyRace_CustomHeroNameMaker</nameMaker>
```
</td>
<td>
(선택 사항) 이 뒷이야기를 가진 폰에 사용할 `RulePackDef`를 설정합니다.
`Childhood`의 override는 `Adulthood` override보다 우선합니다.
Backstory override는 종족 및 문화 namer보다 우선하지만, `pawnKind`와 `xenotype` namer에게는 다시 덮어씌워집니다.
</td></tr>
<tr><td>

```xml
<possessions>
  <li>
    <key>Gun_Autopistol</key>
    <value>1</value>
  </li>
</possessions>
```
</td>
<td>
(선택 사항) 이 폰이 추가로 소유할 물건을 하나 이상 설정합니다.
`Naked Brutality`가 아닌 시나리오에서는 기본 시작 자원과 장비와 함께 최대 두 개의 추가 소지품이 생성될 수 있습니다.
다만 아기 폰의 이유식, 상귀오파지 폰의 hemogen pack, 중독 폰의 시작 약물처럼 더 우선순위가 높은 추가 시작 아이템이 있으면 이 항목은 무시될 수 있습니다.
</td></tr>
<tr><td>

```xml
<shuffleable>true</shuffleable>
```
</td>
<td>
(선택 사항) <code>false</code>로 설정하면 이 뒷이야기는 무작위 생성되지 않습니다.
[[PawnBios|PawnBioDef]]에서 사용됩니다.
</td></tr>
</tbody>
</table>

### <code>AlienRace.AlienBackstoryDef</code> 추가 필드

아래 필드들은 HAR의 `AlienBackstoryDef` 클래스에서만 사용할 수 있으며, 바닐라 `BackstoryDef`에서는 지원되지 않습니다.

<table>
<thead>
<tr><th align="left">필드</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

**RimWorld 1.5+**:
```xml
<forcedTraitsChance>
  <li>
    <defName Degree="1">NaturalMood</defName>
    <chance>50</chance>
  </li>
  <li>
    <defName Degree="2">NaturalMood</defName>
  </li>
  <li>
    <defName>Nimble</defName>
    <chance>50</chance>
  </li>
</forcedTraitsChance>
```

**RimWorld 1.4 and earlier**:
```xml
<forcedTraitsChance>
  <li>
    <defName>NaturalMood</defName>
    <degree>1</degree>
    <chance>50</chance>
  </li>
  <li>
    <defName>NaturalMood</defName>
    <degree>2</degree>
  </li>
  <li>
    <defName>Nimble</defName>
    <chance>50</chance>
  </li>
</forcedTraitsChance>
```
</td>
<td>
(선택 사항) 확률을 가진 강제 특성을 설정합니다. `chance` 값은 <code>0</code>부터 <code>100</code> 사이여야 합니다.
항목은 위에서 아래 순서로 처리되므로, 스펙트럼 특성의 여러 degree를 함께 쓸 경우 먼저 조건을 만족한 첫 항목만 적용됩니다. 위 예시에서는 이 폰이 `Optimist`를 가질 확률이 50%이고, `Optimist`가 붙지 않았다면 `Steadfast`를 갖게 됩니다.

**참고**: 이 필드는 새 바닐라 `BackstoryDef`의 `forcedTraits` 필드와 충돌하지 않도록 원래의 <code>forcedTraits</code>에서 이름이 바뀐 것입니다. 하위 호환성을 위해 HAR의 원래 구문을 그대로 유지합니다.
</td></tr>
<tr><td>

```xml
<disallowedTraitsChance>
  <!-- same syntax as above -->
</disallowedTraitsChance>
```
</td>
<td>
(선택 사항) 금지 특성을 설정합니다. 이 필드도 바닐라 `BackstoryDef`의 `disallowedTraits`와 충돌하지 않도록 이름이 바뀌었습니다.
</td></tr>
<tr><td>

```xml
<workAllows>AllWork</workAllows>
```
</td>
<td>
(선택 사항, 기본값: <code>AllWork</code>) 이 뒷이야기가 허용하는 작업 유형을 설정합니다.
<code>AllWork</code>가 아닌 값이 지정되면, 이 필드의 반대값이 바닐라 <code>workDisables</code> 필드에 덮어써집니다. 이 필드는 구버전 HAR용 뒷이야기와의 하위 호환성, 혹은 금지 작업보다 허용 작업을 쓰는 편이 더 쉬운 경우를 위해 남아 있는 것이며, 그 외에는 사실상 구식입니다.
</td></tr>
<tr><td>

```xml
<maleCommonality>100</maleCommonality>
<femaleCommonality>100</femaleCommonality>
```
</td>
<td>
(선택 사항, 기본값: <code>100</code>) 각 성별에 대해 이 뒷이야기가 등장할 확률(commonality)을 설정합니다. 값은 <code>0</code>에서 <code>100</code> 사이여야 합니다.
보통 특정 성별에서 이 뒷이야기를 완전히 비활성화할 때 사용합니다.
</td></tr>
<tr><td>

```xml
<linkedBackstory>MyRace_LinkedBackstory</linkedBackstory>
```
</td>
<td>
(선택 사항) `Childhood` 뒷이야기에 설정하면, 가능한 경우 지정한 뒷이야기가 이 폰의 성인 뒷이야기로 강제됩니다.

`Adulthood` 뒷이야기에 설정하면, 지정한 아동기 뒷이야기를 가진 폰에게만 이 뒷이야기가 생성됩니다. 또한 이런 식으로 연결된 뒷이야기만 선택되므로, 특정 아동기에 대해 허용되는 성인기 뒷이야기 일부만 따로 지정할 수 있습니다.
</td></tr>
<tr><td>

```xml
<relationSettings>
  <!-- see description -->
</relationSettings>
```
</td>
<td>
(선택 사항) 뒷이야기를 이용해, 이 폰과 기존 관계를 가진 다른 폰이 생성될 확률을 조정할 수 있습니다. 자세한 내용은 [[관계 설정|Relation-Settings]]을 참고하세요.
</td></tr>
<tr><td>

```xml
<forcedHediffs>
  <li>WakeUpTolerance</li>
</forcedHediffs>
```
</td>
<td>
(선택 사항) 지정하면, 이 뒷이야기로 생성된 폰에게 해당 `HediffDef`를 적용합니다. 전신 hediff에만 사용할 수 있으며, hediff는 기본 <code>initialSeverity</code> 값으로 적용됩니다.
</td></tr>
<tr><td>

**RimWorld 1.5+**:
```xml
<passions>
  <Shooting>2</Shooting>
  <Melee>1</Melee>
</passions>
```

**RimWorld 1.4 and earlier**:
```xml
<passions>
  <li><skill>Shooting</skill><xp>2</xp></li>
  <li><skill>Melee</skill><xp>1</xp></li>
</passions>
```
</td>
<td>
(선택 사항) 지정한 스킬의 열정 단계(passion level)를 강제로 설정합니다. `0`은 열정 없음, `1`은 불꽃 하나, `2`는 불꽃 둘입니다.

<strong>참고</strong>: 이 값은 최소 보장값이 아니라, 정확히 그 단계로 덮어쓰는 값입니다.
</td></tr>
<tr><td>

```xml
<bioAgeRange>21~34</bioAgeRange>
```
</td>
<td>
(선택 사항) 이 뒷이야기에 허용되는 생물학적 나이 범위를 설정합니다.

<strong>참고</strong>:
이 값은 폰 생성 시 뒷이야기가 유효한지 검사할 때만 사용됩니다.
이 범위가 폰의 `PawnKindDef`나 종족이 허용하는 나이 범위를 벗어나면, 이 뒷이야기는 절대 선택되지 않습니다.
</td></tr>
<tr><td>

```xml
<chronoAgeRange>21~85</chronoAgeRange>
```
</td>
<td>
(선택 사항) 이 뒷이야기에 허용되는 연대기적 나이 범위를 설정합니다.

<strong>참고</strong>:
이 값 역시 폰 생성 시 뒷이야기가 유효한지 검사할 때만 사용됩니다.
이 범위가 폰의 `PawnKindDef`나 종족이 허용하는 나이 범위를 벗어나면, 이 뒷이야기는 절대 선택되지 않습니다.
</td></tr>
<tr><td>

```xml
<forcedItems>
  <MedicineIndustrial>1</MedicineIndustrial>
</forcedItems>
```
</td>
<td>
(선택 사항) 지정하면, 이 뒷이야기를 가진 폰의 인벤토리에 해당 아이템이 추가됩니다. 바닐라 <code>possessions</code> 필드와 달리, 여기서 지정한 아이템은 추가 소지품 제한을 무시하며 시작 물자와 함께 바닥에 놓이지 않고 폰의 인벤토리에 직접 들어갑니다.
</td></tr>
</tbody>
</table>
