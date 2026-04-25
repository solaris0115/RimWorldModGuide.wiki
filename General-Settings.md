이 페이지에 나오는 모든 설정은 종족 Def의 `<alienRace>` 속성 안에 있는 `<generalSettings>` 태그에 들어갑니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <!-- General settings go here. -->
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

별도 명시가 없다면 **모든 설정은 선택 사항**입니다. 특히 종족 Def를 `HumanRace`에서 상속하고 있다면, 실제로 필요하지 않은 설정은 넣지 않는 것을 강력히 권장합니다.

## 기본 설정
여기서는 종족의 기본적인 설정을 다룹니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>

<tr><td>

```xml
<maleGenderProbability>0.3</maleGenderProbability>
```
</td><td>
<code>0.5</code>
</td><td>
종족의 성비를 설정합니다. (예를 들어 <code>maleGenderProbability</code>가 0.3이면, 무작위로 생성되는 종족 구성원 중 30%는 남성이고 70%는 여성이라는 뜻입니다.)
</td></tr>
<tr><td>

```xml
<growthAges>
  <li>7</li>
  <li>10</li>
  <li>13</li>
</growthAges>
```
</td><td>
<code>7, 10, 13</code>
</td><td>
아동이 성장 순간을 겪는 나이입니다.<br/>
`lifeStageWorkSettings`의 나이도 이 값 중 하나와 맞아야 하며, 그렇지 않으면 이 나이에서 성장 상태가 함께 초기화됩니다.
</td></tr>
<tr><td>

```xml
<forcedRaceTraitEntries>
  <!-- 25% chance to apply Sanguine to males, 10% chance to apply to females -->
  <li>
    <defName Degree="2">NaturalMood</defName>
    <chance>50</chance>
    <commonalityMale>50</commonalityMale>
    <commonalityFemale>20</commonalityFemale>
  </li>
  <!-- 50% chance to apply Hard Worker or Industrious -->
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
  <!-- flat 50% chance to apply Beautiful -->
  <li>
    <defName Degree="2">Beauty</defName>
    <chance>50</chance>
  </li>
  <!-- flat 50% chance to apply Gay (not a spectrum trait) -->
  <li>
    <defName>Gay</defName>
    <chance>50</chance>
  </li>
  <!-- always apply Psychopath -->
  <li>
    <defName>Psychopath</defName>
  </li>
</forcedRaceTraitEntries>
```
</td><td>
(None)
</td><td>
<strong>RimWorld 1.5+</strong>:<br/><br/>
종족에 강제 특성을 추가합니다. 필요하다면 확률과 성별별 commonality도 함께 지정할 수 있습니다. 성별 commonality는 생성 시 "두 번째 판정"처럼 작동합니다. 예를 들어 <code>chance</code>가 50이고 <code>maleCommonality</code>가 50이면, 남성 구성원이 해당 특성을 얻을 확률은 25%입니다.<br/><br/>
강제 특성은 종족의 일반 특성 개수 제한에 포함되지 않습니다.<br/><br/>
같은 스펙트럼 특성에 속한 여러 항목은 순서대로 판정되며, 앞선 판정이 성공하면 뒤 항목은 무시됩니다.
</td></tr>
<tr><td>

```xml
<forcedRaceTraitEntries>
  <li>
    <defName>NaturalMood</defName>
    <degree>2</degree>
    <chance>50</chance>
    <commonalityMale>50</commonalityMale>
    <commonalityFemale>20</commonalityFemale>
  </li>
  <li>
    <defName>Nerves</defName>
    <degree>2</degree>
    <chance>50</chance>
    <commonalityMale>50</commonalityMale>
  </li>
  <li>
    <defName>Beauty</defName>
    <degree>2</degree>
    <chance>50</chance>
  </li>
  <li>
    <defName>Gay</defName>
    <chance>50</chance>
  </li>
  <li>
    <defName>Psychopath</defName>
  </li>
</forcedRaceTraitEntries>
```
</td><td>
(None)
</td><td>
<strong>RimWorld 1.4 이하</strong>:<br/><br/>
RimWorld 1.4 이하용 HAR는 특성 degree를 더 명시적으로 적어야 하며, count 선택 구문은 지원하지 않습니다.
</td></tr>
<tr><td>

```xml
<disallowedTraits>
  <!-- 50% chance to disallow Staggeringly Ugly -->
  <li>
    <defName Degree="-2">Beauty</defName>
    <chance>50</chance>
  </li>
  <!-- disallow Pyromaniac -->
  <li>
    <defName>Pyromaniac</defName>
  </li>
</disallowedTraits>
```
</td><td>
(None)
</td><td>
종족에게 해당 특성이 생성되지 않도록 막습니다. 구문은 <code>forcedRaceTraitEntries</code>와 같습니다.<br/><br/>기본적으로는 지정한 특성을 완전히 금지합니다. 다만 <code>chance</code>를 지정하면, 그 특성의 commonality를 사실상 줄이는 방식으로 작동합니다. 예를 들어 어떤 특성에 <code>chance</code> 10을 주면 인간에게 생성되는 빈도의 1/10만큼만 생성됩니다.
</td></tr>
<tr><td>

```xml
<traitCount>2~3</traitCount>
<additionalTraits>1~5</additionalTraits>
```
</td><td>
<code>2~3</code><br/><code>0</code>
</td><td>
종족 구성원이 생성 시 가지게 될 특성 개수를 바꿉니다.<br/><br/>참고로 <code>additionalTraits</code>는 사실상 중복 기능입니다. 두 범위를 단순히 더해서 최종 특성 개수를 결정하기 때문입니다.
</td></tr>
<tr><td>

```xml
<immuneToAge>true</immuneToAge>
```
</td><td>
<code>false</code>
</td><td>
Bad Back, Frail, Dementia 같은 노화 관련 질환이 종족에 적용되지 않게 합니다. 정확히는 `HediffGiver_Birthday` 하위 클래스가 이 종족에 대해 실행되지 않게 만듭니다.
</td></tr>
<tr><td>

```xml
<chemicalSettings>
  <li>
    <chemical>Smokeleaf</chemical>
    <reactions>
      <li Class="IngestionOutcomeDoer_GiveHediff">
        <hediffDef>LungFailure</hediffDef>
        <severity>0.75</severity>
      </li>
    </reactions>
  </li>
  <li>
    <chemical>Luciferium</chemical>
    <ingestible>false</ingestible>
  </li>
</chemicalSettings>
```
</td><td>
(None)
</td><td>
<code>IngestionOutcomeDoer</code> 노드를 추가해 특정 약물에 대한 종족의 반응을 바꾸거나, 아예 특정 약물을 복용하지 못하게 만들 수 있습니다. 참고로 <code>&lt;chemical&gt;</code>은 <code>Psychite</code>, <code>Alcohol</code> 같은 `ChemicalDef`의 `defName`을 의미하며, <code>Yayo</code>나 <code>Beer</code> 같은 섭취 가능 `ThingDef`를 뜻하는 것은 아닙니다.
</td></tr>
<tr><td>

```xml
<validBeds>
  <li>AlienRaceDefName</li>
</validBeds>
```
</td><td>
(None)
</td><td>
지정하면 종족 구성원은 해당 침대에서만 잘 수 있습니다. 기본값이거나 비워 두면, 인간이 사용할 수 있는 침대는 모두 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<maxDamageForSocialfight>6</maxDamageForSocialfight>
```
</td><td>
<code>INTMAX</code>
</td><td>
사교 싸움 중 종족 구성원이 한 번의 공격으로 줄 수 있는 근접 피해량을 제한할 수 있습니다. 맨손 공격이 강한 종족에 특히 유용하며, 인간보다 훨씬 강한 공격력을 그대로 두면 사교 싸움에서 심각한 피해를 입힐 수 있습니다.
</td></tr>
<tr><td>

```xml
<allowHumanBios>true</allowHumanBios>
```
</td><td>
<code>false</code>
</td><td>
인간용 <code>PawnBio</code> 항목을 종족에서도 사용할 수 있게 합니다. 이것은 바닐라 게임에 포함된 "preset" 또는 "backer" 폰으로, Ludeon 직원과 초기 후원자가 만든 특정 캐릭터를 뜻합니다. 종족이 전부 커스텀 뒷이야기만 쓰는 경우에는 잘 맞지 않을 수 있습니다.
</td></tr>
<tr><td>

```xml
<immuneToXenophobia>true</immuneToXenophobia>
```
</td><td>
<code>false</code>
</td><td>
<code>true</code>로 설정하면, 인간은 종족 구성원에 대해 Xenophobia 및 Xenophilia 특성에서 비롯되는 외계 혐오/선호 생각을 갖지 않게 됩니다.
</td></tr>
<tr><td>

```xml
<notXenophobistTowards>
  <li>OtherAlien</li>
  <li>AnotherAlien</li>
</notXenophobistTowards>
```
</td><td>
(None)
</td><td>
종족이 Xenophobia나 Xenophilia 기준으로 "다른 종족"으로 취급하지 않을 종족을 지정할 수 있습니다.<br/><br/>보통 유전적으로 비슷한 하위 종족을 지정할 때 사용합니다.
</td></tr>
<tr><td>

```xml
<minAgeForAdulthood>315</minAgeForAdulthood>
```
</td><td>
<code>20</code>
</td><td>
종족 구성원이 성인기 뒷이야기를 가질 수 있는 최소 나이를 설정합니다.
</td></tr>
<tr><td>

```xml
<humanRecipeImport>true</humanRecipeImport>
```
</td><td>
<code>false</code>
</td><td>
<code>true</code>로 설정하면 인간의 모든 수술 제조법을 종족에 복사합니다.<br/><br/>종족 Def를 `HumanRace`에서 상속했다면, 종족의 <code>recipe</code> 목록에 <code>Inherit="False"</code>를 따로 주지 않는 이상 <code>Human</code> ThingDef에 직접 적힌 제조법은 이미 상속받고 있습니다. 이 설정을 켜면 바이오닉이나 임플란트 추가 같은 간접적으로 붙는 제조법까지 함께 복사됩니다.
</td></tr>
<tr><td>


```xml
<ageSkillFactorCurve>
  <points>
    <li>(3, 0.2)</li>
    <li>(18, 1)</li>
    <li>(35, 1)</li>
    <li>(60, 1.6)</li>
  </points>
</ageSkillFactorCurve>
```
</td><td>
As shown
</td><td>
폰 생성 시 나이에 따라 스킬에 곱해지는 계수 곡선입니다.
</td></tr>
<tr><td>

```xml
<lovinIntervalHoursFromAge>
  <points>
    <li>(16, 1.5)</li>
    <li>(22, 1.5)</li>
    <li>(30, 4)</li>
    <li>(50, 12)</li>
    <li>(75, 36)</li>
  </points>
</lovinIntervalHoursFromAge>
```
</td><td>
As Shown
</td><td>
<strong>RimWorld 1.4 전용</strong>:<br/><br/>
종족 구성원이 얼마나 자주 연애 상호작용을 하는지에 대한 값 곡선을 커스터마이즈할 수 있습니다. 왼쪽 값은 나이(년), 오른쪽 값은 상호작용 사이의 평균 시간(시간 단위)입니다. 예를 들어 예시의 인간 기본 곡선을 쓰면, 26세 폰은 1.5와 4.0 사이의 중간값인 약 3.25를 갖습니다.
</td></tr>
<tr><td>

```xml
<canLayDown>false</canLayDown>
```
</td><td>
<code>true</code>
</td><td>
종족이 침대에서 자는 종족인지 여부를 결정합니다. <code>false</code>로 설정하면, 종족 구성원은 대신 선 자세로 잠을 잡니다.
</td></tr>
<tr><td>

```xml
<factionRelations>
  <li>
    <factions>
      <li>FactionExample</li>
    </factions>
    <goodwill>
      <min>-100</min>
      <max>100</max>
    </goodwill>
  </li>
</factionRelations>
```
</td><td>
(None)
</td><td>
종족 구성원을 <code>basemember</code>로 사용하는 세력의 시작 goodwill을 커스텀으로 설정할 수 있습니다. <code>permanentEnemy</code>나 <code>naturalEnemy</code>가 없는 세력은 기본적으로 무작위 시작 goodwill을 갖습니다.
</td></tr>
<tr><td>

```xml
<corpseCategory>CategoryDef</corpseCategory>
```
</td><td>
<code>alienCorpseCategory</code>
</td><td>
종족 시체가 분류될 <code>ThingCategoryDef</code>를 설정합니다. 기본값은 HAR가 추가한 <code>alienCorpseCategory</code>입니다.
</td></tr>
</tbody>
</table>

### 능력

<strong>RimWorld 1.4+ 전용</strong> - 아래 구문을 사용하면 바닐라와 호환되는 <code>AbilityDef</code> 항목을 종족에 추가할 수 있습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <abilities>
    
        <!-- always added -->
        <li>FireSpew</li>
    
        <!-- 50% chance of being added to any given pawn -->
        <li>
          <defName>FoamSpray</defName>
          <chance>50</chance>
        </li>
    
        <!-- randomly select 2 distinct options -->
        <li>
          <options>
            <li>AcidSpray</li>
            <li>FireBurst</li>
            <li>AnimalWarcall</li>
          </options>
          <count>2</count>
        </li>
    
        <!-- always added for male pawns -->
        <li>
          <defName>MyRace_CustomMaleAbility</defName>
          <commonalityFemale>0</commonalityFemale>
        </li>
    
        <!-- 75% chance of adding both for female pawns -->
        <li>
          <options>
            <li>MyRace_CustomFemaleAbilityA</li>
            <li>MyRace_CustomFemaleAbilityB</li>
          </options>
          <commonalityFemale>75</commonalityFemale>
          <commonalityMale>0</commonalityMale>
        </li>
    
      </abilities>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

Extension Graphics와 비슷하게, 더 복잡한 로직을 위해 항목을 중첩해서 쓸 수도 있습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <abilities>
  
        <li>
          <!-- always added -->
          <defName>FoamSpray</defName>
          <chance>100</chance>
          <options>
            <li>
              <!-- 50% chance that two of the following are added -->
              <chance>50</chance>
              <options>
                <li>AcidSpray</li>
                <li>FireBurst</li>
                <li>AnimalWarcall</li>
              </options>
              <count>2</count>
            </li>
            <!-- always added -->
            <li>FireSpew</li>
          </options>
          <count>2</count>
        </li>
  
      </abilities>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

## Alien Part Generator
이 설정들은 종족의 여러 그래픽 요소를 커스터마이즈할 때 사용합니다.

이 섹션의 모든 태그는 <code>generalSettings</code> 안에 있는 <code>alienPartGenerator</code> 태그 안에 들어갑니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <alienPartGenerator>
        <!-- Alien part generator settings go here -->
      </alienPartGenerator>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

### 색상 채널

종족의 색상 채널을 설정합니다. 각 채널의 색상 값은 폰 생성 시 결정되며, 해당 폰이 존재하는 동안 일관되게 유지됩니다.

**주의**: RimWorld v1.4부터는 피부색과 머리색 유전자가 색상 채널보다 우선합니다. 따라서 피부와 머리에 색상 채널을 사용하고 싶다면, 종족에서 해당 유전자를 비활성화해야 합니다. 자세한 내용은 [[종족 제한|Race-Restriction]]을 참고하세요.

```xml
<colorChannels>
  <li>
    <name>skin</name>
    <first Class="AlienRace.ColorGenerator_SkinColorMelanin">
      <minMelanin>0</minMelanin>
      <maxMelanin>1</maxMelanin>
    </first>
    <second Class="AlienRace.ColorGenerator_CustomAlienChannel">
      <colorChannel>skin_1</colorChannel>
    </second>
  </li>
  <li>
    <name>hair</name>
    <first Class="ColorGenerator_Options">
      <options>
        <li>
          <weight>10</weight>
          <only>RGBA(0.000, 1.000, 0.000, 1.000)</only>
        </li>
        <li>
          <weight>10</weight>
          <only>RGBA(0, 128, 255, 255)</only>
        </li>
        <li>
          <weight>10</weight>
          <only>RGBA(0.000, 0.000, 1.000, 1.000)</only>
        </li>
      </options>
    </first>
    <second Class="ColorGenerator_Single">
      <color>RGBA(128, 255, 0, 255)</color>
    </second>
  </li>
</colorChannels>
```

각 채널의 <code>second</code> 부분은 기본적으로는 사용되지 않지만, 그래도 반드시 있어야 합니다. 쓸 계획이 없다면 흰색으로 두는 것을 권장합니다.

기본적으로는 바닐라 호환성을 위해 아래 색상 채널들이 자동으로 만들어집니다.

<table>
<thead>
<tr><th align="left">채널</th><th align="left">값</th></tr>
</thead>
<tbody>
<tr><td>
<code>base</code>
</td><td>
색 적용 없음 (흰색)
</td></tr>
<tr><td>
<code>skin</code>
</td><td>
피부색 (멜라닌 기반)
</td></tr>
<tr><td>
<code>hair</code>
</td><td>
머리색 (바닐라 팔레트)
</td></tr>
<tr><td>
<code>tattoo</code>
</td><td>
문신 색상 (바닐라 팔레트)
</td></tr>
<tr><td>
<code>favorite</code>
</td><td>
<strong>RimWorld v1.4 이상:</strong><br/>
선호 색상 (바닐라 팔레트)<br/>
모드로 선호 색상이 바뀌었을 경우, 두 번째 채널에는 원래 색상이 들어 있습니다.
</td></tr>
<tr><td>
<code>ideo</code>
</td><td>
<strong>RimWorld v1.5 이상:</strong><br/>
이데올로기 색상<br/>
두 번째 채널에는 이데올로기 의류 색상이 들어 있습니다.
</td></tr>
<tr><td>
<code>mech</code>
</td><td>
<strong>RimWorld v1.5 이상:</strong><br/>
세력 메카 색상<br/>
</td></tr>
</tbody>
</table>

위 이름 중 하나를 사용해 목록 항목을 추가하면 해당 기본 채널을 덮어씁니다. 종족을 <code>HumanRace</code>에서 상속했다면 <code>skin</code> 목록 항목은 이미 상속받고 있으므로, 직접 정의하고 싶다면 <code>colorChannels</code> 태그에 <code>Inherit="False"</code>를 추가해야 합니다.

### 커스텀 ColorGenerator

기본 ColorGenerator를 사용할 경우, 프레임워크는 모든 명시적 <code>options</code> 또는 <minValue>와 <maxValue> 사이의 제한된 샘플 값을 이용해 Ideology 스타일링 스테이션의 색상 옵션을 채웁니다. 여기에 추가 옵션을 더하고 싶다면 아래 인터페이스를 사용해 C#에서 커스텀 ColorGenerator를 만들 수 있습니다.

```cs
public interface IAlienChannelColorGenerator
{
  public List<Color> AvailableColors(Pawn pawn);

  public List<ColorGenerator> AvailableGenerators(Pawn pawn);
}
```

이 인터페이스 사용 예시는 [여기](https://github.com/erdelf/AlienRaces/blob/Dev/Source/AlienRace/AlienRace/ColorGenerators.cs#L41-L68)에서 볼 수 있습니다.

### 추가 설정

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<borderScale>2.0</borderScale>
```
</td><td>
<code>1.0</code>
</td><td>
<strong>RimWorld v1.3 이상</strong><br/><br/>
종족의 pawn atlas(렌더 캐시) 물리 크기를 설정합니다. 아주 큰 drawSize나 잘려 나가는 BodyAddon이 있을 때만 이 값을 키우면 됩니다.<br/><br/>
HD Pawn Rendering, Vanilla Expanded Framework처럼 pawn 렌더 캐시를 비활성화하는 모드를 쓰고 있다면 이 설정은 효과가 없습니다. (그리고 그 경우에는 필요도 없습니다.)
</td></tr>
<tr><td>

```xml
<atlasScale>2</atlasScale>
```
</td><td>
<code>1</code>
</td><td>
<strong>RimWorld v1.3 이상</strong><br/><br/>
pawn atlas(렌더 캐시)의 해상도 배율을 설정합니다. 값을 올리면 폰이 덜 흐려지며, 특히 Camera+ 같은 모드로 바닐라보다 더 멀리 확대할 때 효과가 있습니다. 다만 폰이 차지하는 메모리도 기하급수적으로 늘어납니다.<br/><br/>
HD Pawn Rendering, Vanilla Expanded Framework처럼 pawn 렌더 캐시를 비활성화하는 모드를 쓰고 있다면 이 설정은 효과가 없습니다. (그리고 그 경우에는 필요도 없습니다.)
</td></tr>
<tr><td>

```xml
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
```
</td><td>
(See Desc.)
</td><td>
<strong>RimWorld v1.4 이상</strong><br/><br/>
<code>headTypes</code>는 종족이 사용할 수 있는 `HeadTypeDef`를 결정합니다.<br/><br/>
종족을 <code>BasePawn</code>에서 상속했다면 반드시 이 목록을 제공해야 하며, 그렇지 않으면 종족이 머리 없이 생성됩니다. <code>HumanRace</code>에서 상속했다면 위에 나온 기본값을 상속받습니다. 이 값들을 모두 원하지 않는다면 <code>Inherit</code> 속성을 <code>false</code>로 두면 됩니다.

```xml
<headTypes Inherit="False">
  <li>MyCustomHeadTypeDef</li>
</headTypes>
```
</td></tr>
<tr><td>

```xml
<aliencrowntypes>
  <li>Average_Normal</li>
  <li>Average_Wide</li>
  <li>Average_Pointy</li>
  <li>Narrow_Normal</li>
  <li>Narrow_Pointy</li>
  <li>Narrow_Wide</li>
</aliencrowntypes>
```
</td><td>
(See Desc.)
</td><td>
<strong>RimWorld v1.3 이하 전용</strong> - 1.4 이후에는 <code>headTypes</code>로 대체되었습니다.<br/><br/>
Crown type은 종족이 사용하는 머리 형태입니다. 바닐라의 여섯 가지 머리 형태를 사용할 수도 있고, 직접 커스텀 타입을 만들 수도 있습니다. Crown type은 임의 문자열이지 어떤 Def를 참조하는 값은 아닙니다. 다만 지정한 타입과 일치하는 텍스처를 찾지 못하면 오류가 나고 pawn renderer가 망가질 수 있습니다.<br/><br/>
종족을 <code>BasePawn</code>에서 상속했다면 <code>aliencrowntypes</code>의 기본값은 <code>Average_Normal</code> 하나뿐입니다. <code>HumanRace</code>에서 상속했다면 바닐라의 여섯 crown type을 모두 상속받습니다. 모두 원하지 않는다면 <code>Inherit</code>를 <code>false</code>로 두면 됩니다.

```xml
<aliencrowntypes Inherit="False">
  <li>MyCustomCrownType</li>
</aliencrowntypes>
```
</td></tr>
<tr><td>

```xml
<alienbodytypes>
  <li>Male</li>
  <li>Female</li>
  <li>Thin</li>
  <li>Hulk</li>
  <li>Fat</li>
</alienbodytypes>
```
</td><td>
(As Shown)
</td><td>
<strong>RimWorld v1.3 이하 전용</strong> - 1.4 이후에는 <code>bodyTypes</code>로 이름이 바뀌었습니다.<br/><br/>
종족이 사용할 수 있는 몸체 형태를 지정합니다. 이 값들은 `BodyTypeDef`의 <code>defName</code>입니다. 바닐라 body type은 <code>Core/Defs/Misc/BodyTypeDefs</code>에서 확인할 수 있습니다.<br/><br/>
직접 `BodyTypeDef`를 정의해 커스텀 몸체 형태를 만들고 여기에 나열할 수도 있습니다.<br/><br/>
crown type과 마찬가지로, 종족을 <code>HumanRace</code>에서 상속했다면 바닐라 body type 다섯 가지와 인간에 패치된 모드 body type까지 함께 상속받습니다. 이를 막으려면 <code>Inherit="False"</code>를 사용해야 합니다.
</td></tr>
<tr><td>

```xml
<useGenderedHeads>false</useGenderedHeads>
```
</td><td>
<code>true</code>
</td><td>
<strong>RimWorld 1.3 이하 전용</strong> - 1.4에서 제거되었습니다. 무성별 머리를 쓰고 싶다면 [[확장 그래픽|Extension-Graphics]]으로 성별 텍스처를 덮어쓰거나, 성별 제한이 없는 커스텀 <code>HeadTypeDef</code>를 만들어야 합니다.<br/><br/>

<code>false</code>로 설정하면 남녀 폰 머리에 같은 텍스처를 사용합니다. 바닐라 인간은 성별 머리를 사용하므로, 이 기능을 끄면 커스텀 머리 텍스처를 직접 제공해야 합니다.
</td></tr>
<tr><td>

```xml
<useGenderedBodies>true</useGenderedBodies>
```
</td><td>
<code>false</code>
</td><td>
<strong>RimWorld 1.3 이하 전용</strong> - 1.4에서 제거되었습니다. 성별 몸체를 쓰고 싶다면 [[확장 그래픽|Extension-Graphics]]으로 성별별 텍스처를 지정해야 합니다.<br/><br/>

<code>true</code>로 설정하면 폰 몸체에 남녀 텍스처 variant를 사용합니다. 바닐라 인간은 성별 몸체를 사용하지 않으므로, 이 기능을 켜면 커스텀 몸체 텍스처를 제공해야 합니다.
</td></tr>
<tr><td>

```xml
<customDrawSize>(1.5, 1.5)</customDrawSize>
<customHeadDrawSize>
(1.25, 1.25)
</customHeadDrawSize>
<customPortraitDrawSize>
(0.8, 0.8)
</customPortraitDrawSize>
<customPortraitHeadDrawSize>
(0.7, 0.7)
</customPortraitHeadDrawSize>
```
</td><td>
<code>(1.0, 1.0)</code>
</td><td>
종족의 머리와 몸체 크기를 더 작게 또는 더 크게 조절할 수 있습니다. 머리 장비와 의류는 각각 머리와 몸체의 drawSize에 맞춰집니다.<br/><br/>
다만 머리나 몸체의 drawSize를 바꾸면, 텍스처 중심을 기준으로 확대/축소가 이뤄지기 때문에 렌더 위치가 어긋날 수 있습니다. 아래의 <code>headOffset</code>를 참고하세요.
</td></tr>
<tr><td>

```xml
<customFemaleDrawSize />
<customFemaleHeadDrawSize />
<customFemalePortraitDrawSize />
<customFemalePortraitHeadDrawSize />
```
</td><td>
<code>(1.0, 1.0)</code>
</td><td>
<strong>Rimworld v1.4 이상 전용</strong><br/><br/>
위 값들과 같지만, 종족의 여성 폰에만 따로 적용됩니다.
</td></tr>
<tr><td>

```xml
<headOffset>(0.25, 0.15)</headOffset>
```
</td><td>
<code>(0.0, 0.0)</code>
</td><td>
몸체를 기준으로 한 머리의 렌더 위치를 바꿉니다. 보통 머리나 몸체 drawSize를 바꿨을 때 생기는 정렬 문제를 보정하는 데 사용합니다.
</td></tr>
<tr><td>

```xml
<headFemaleOffset>(0.15, 0.25)</headFemaleOffset>
```
</td><td>
<code>(0.0, 0.0)</code>
</td><td>
<strong>Rimworld v1.4 이상 전용</strong><br/><br/>
여성 폰의 머리 렌더 위치를 바꿉니다.
</td></tr>
<tr><td>

```xml
<headOffsetDirectional>
  <north>
    <layerOffset>0.1</layerOffset>
    <offset>(0.0, 0.1)</offset>
    <bodyTypes>
      <Hulk>(0.0, 0.3)</Hulk>
      <Fat>(0.0, -0.1)</Hulk>
    </bodyTypes>
    <portraitBodyTypes>
      <Hulk>(0.0, 0.3)</Hulk>
      <Fat>(0.0, -0.1)</Hulk>
    </portraitBodyTypes>
    <headTypes>
      <Male_AverageNormal>(0.0, -0.1)</Male_AverageNormal>
      <Female_AverageNormal>(0.0, 0.2)</Female_AverageNormal>
    </headTypes>
    <portraitHeadTypes>
      <Male_AverageNormal>(0.0, -0.1)</Male_AverageNormal>
      <Female_AverageNormal>(0.0, 0.2)</Female_AverageNormal>
    </portraitHeadTypes>
  </north>
  <south>
    <!-- same options as above -->
  </south>
  <east>
    <!-- same options as above -->
  </east>
  <west>
    <!-- same options as above -->
  </west>
</headOffsetDirectional>
```
</td><td>
(None)
</td><td>
<strong>RimWorld 1.5+</strong> - 1.4에서는 이 태그 이름이 `headOffsetSpecific`이었습니다. 1.5로 오면서 이름이 바뀌었습니다.<br/><br/>
몸체를 기준으로 한 머리의 렌더 위치를 바꿉니다.
최종 렌더 오프셋을 계산할 때, 이 값들은 기본 <code>headOffset</code>에 더해집니다.<br/><br/>
모든 태그는 선택 사항이며, 생략한 값은 <code>0.0, 0.0</code>을 기본값으로 사용합니다.
<code>&lt;west&gt;</code> 값을 주지 않으면 자동으로 <code>&lt;east&gt;</code> 값을 복사합니다.
</td></tr>
<tr><td>

```xml
<headOffsetDirectional>
  <north>(0.0, 0.1)</north>
  <south>(0.0, 0.1)</south>
  <east>(-0.1, 0.1)</east>
  <west>(0.1, 0.1)</west>
</headOffsetDirectional>
```
</td><td>
<code>(0.0, 0.0)</code>
</td><td>
<strong>RimWorld 1.4 이하</strong><br/><br/>
몸체 기준 머리의 상대 위치를 방향별로 개별 조정합니다. 어떤 방향을 생략하면 기본값 <code>0.0, 0.0</code>을 사용합니다.
</td></tr>
<tr><td>

```xml
<headFemaleOffsetDirectional>
  <!-- see example above -->
</headFemaleOffsetDirectional>
```
</td><td>
(None)
</td><td>
<strong>Rimworld v1.5+</strong> - RimWorld 1.4에서는 이 태그 이름이 <code>headFemaleOffsetSpecific</code>이었습니다.<br/><br/>
여성 폰의 머리 렌더 위치를 바꿉니다. 동작 방식은
<code>&lt;headOffsetSpecific&gt;</code>와 동일합니다.
</td></tr>
<tr><td>

```xml
<headBodyPartDef>AlienHead</headBodyPartDef>
```
</td><td>
<code>Head</code>
</td><td>
종족 폰이 시각적으로 참수된 상태인지 판단할 때 사용할 <code>BodyPartDef</code>를 결정합니다.
</td></tr>
<tr><td>

```xml
<getsGreyAt>50</getsGreyAt>
```
</td><td>
<code>40</code>
</td><td>
<strong>RimWorld 1.3 이하</strong> - RimWorld v1.4 이상에서는 아래의 <code>oldHair</code> 관련 옵션을 사용하세요.<br /><br />
종족 구성원의 머리가 희어지기 시작하는 나이를 결정합니다.
</td></tr>
<tr><td>

```xml
<oldHairAgeRange>65.0~85.0</oldHairAgeRange>
```
</td><td>
(None)
</td><td>
<strong>RimWorld v1.4 이상</strong><br /><br />
종족 구성원의 머리색이 나이 때문에 바뀔 수 있는 나이 범위를 설정합니다.
이 범위 안에서는 나이가 많을수록 머리색이 바뀔 확률이 올라가고,
최대값 이상이 되면 항상 머리색이 바뀝니다.<br /><br />
이 값과 <code>getGreyAt</code>가 둘 다 있으면 이 값이 우선합니다.
</td></tr>
<tr><td>

```xml
<oldHairAgeCurve>
  <points>
    <li>(0, 0)</li>
    <li>(65, 0)</li>
    <li>(75, 0.7)</li>
    <li>(85, 1)</li>
  </points>
</oldHairAgeCurve>
```
</td><td>
(None)
</td><td>
<strong>RimWorld v1.4 이상</strong><br /><br />
종족 구성원의 머리색이 나이 때문에 바뀌는 시점을 결정하는 <code>SimpleCurve</code>를 설정합니다. 이 값이 있으면 <code>getGreyAt</code>와 <code>oldHairAgeRange</code>를 모두 덮어씁니다.
</td></tr>
<tr><td>

```xml
<oldHairColorGen Class="ColorGenerator_Options">
  <options>
    <li>
      <min>(0.65,0.65,0.65)</min>
      <max>(0.85,0.85,0.85)</max>
    </li>
  </options>
</oldHairColorGen>
```
</td><td>
(As Shown)
</td><td>
<strong>RimWorld v1.4 이상</strong><br /><br />
위 옵션에 따라 종족 구성원의 머리색이 노화 때문에 바뀌어야 할 때 사용할 <code>ColorGenerator</code>를 설정합니다.<br /><br />
예시에 나온 회색 값은 인간 기본값입니다.
</td></tr>
<tr><td>

```xml
<offsetDefaults>
  <li>
    <name>NewOffset</name>
    <offsets>
      <!-- offsets here -->
    </offsets>
  </li>
</offsetDefaults>
```
</td><td>
(None)
</td><td>
여러 BodyAddon이 함께 사용할 수 있는 공용 이름付き [[신체 애드온|Body-Addons]] 오프셋 세트를 설정합니다. 옵션과 구문은 BodyAddons 문서를 참고하세요.
</td></tr>
<tr><td>

```xml
<anchorReplacements>
  <li>
    <originalTag>LeftEye</originalTag>
    <originalGroup>Torso</originalGroup>
    <replacement>
      <rotation>West</rotation>
      <tag>LeftEye</tag>
      <canMirror>false</canMirror>
      <crownType>Narrow</crownType>
      <offset>(-0.12, 0, 0.26)</offset>
      <range>0</range>
      <layer>Head</layer>
      <debugColor>(0,0,0,1)</debugColor>
    </replacement>
    <offsets>
      <!-- Same offset syntax as body addons -->
    </offsets>
  </li>
</anchorReplacements>
```
</td><td>
(None)
</td><td>
종족 전용 wound anchor 교체를 허용합니다. 오프셋은 [[신체 애드온|Body-Addons]]의 옵션과 구문을 사용합니다.
</td></tr>
</tbody>
</table>

### BodyAddons

*(자세한 내용은 [[신체 애드온|Body-Addons]] 문서를 참고하세요.)*

BodyAddon은 종족 구성원에게 특징적인 귀, 꼬리, 뿔, 기타 눈에 보이는 신체 요소를 추가로 렌더링할 때 사용합니다. 이 기능은 프레임워크 초기 버전의 꼬리 렌더러를 확장한 것입니다.

BodyAddon은 <code>alienPartGenerator</code> 안의 <code>bodyAddons</code> 태그에 나열합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <alienPartGenerator>
        <bodyAddons>
          <!-- Body addons are listed here -->
        </bodyAddons>
      </alienPartGenerator>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

## 번식 및 아동 (Biotech DLC 전용)

아래 설정은 Biotech 호환성을 위한 것이며, Biotech DLC가 활성화되어 있을 때만 적용됩니다.

### 유전자 설정

아래 설정은 <code>generalSettings</code> 태그 바로 아래에 적습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <!-- Gene settings are listed here -->
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

별도 언급이 없다면 아래 설정은 모두 선택 사항입니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<raceGenes>
  <li>
    <defName>Hair_LightTeal</defName>
    <commonalityFemale>0</commonalityFemale>
  </li>
  <li>
    <defName>Hair_Pink</defName>
    <commonalityMale>0</commonalityMale>
  </li>
  <li>
    <defName>WoundHealing_Fast</defName>
    <chance>100</chance>
  </li>
  <li>
    <defName>ViolenceDisabled</defName>
    <chance>50</chance>
  </li>
</raceGenes>
```
</td><td>
제노타입과 관계없이 종족이 항상 가져야 하는 유전자를 설정합니다.<br/><br/>
이 값은 Baseliner에도 적용됩니다.
</td></tr>
<tr><td>

```xml
<growthFactorByAge>
  <points>
    <li>(0,1)</li>
    <li>(6,1)</li>
    <li>(7,0.75)</li>
    <li>(13,0.75)</li>
  </points>
</growthFactorByAge>
```
</td><td>
종족 아동이 나이에 따라 성장 포인트를 얼마나 빠르게 쌓는지 설정합니다. 예시의 곡선은 인간 기본값에 가깝습니다.
</td></tr>
</tbody>
</table>

### 아동 설정

아래 설정도 <code>generalSettings</code> 태그 바로 아래에 적습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <!-- Reproduction settings are listed here -->
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

별도 언급이 없다면 아래 설정은 모두 선택 사항입니다.

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<growthAges>
  <li>7</li>
  <li>10</li>
  <li>13</li>
</growthAges>
```
</td><td>
종족 아동이 성장 순간을 겪는 나이를 설정합니다.<br/><br/>
인간 기본값은 예시에 나온 그대로입니다.
</td></tr>
<tr><td>

```xml
<newbornBackstoryFilter>
  <li>
    <categories>
      <li>CommonAlienCategory</li>
    </categories>
    <commonality>0.75</commonality>
  </li>
  <li>
    <categories>
      <li>UncommonAlienCategory</li>
    </categories>
    <commonality>0.25</commonality>
  </li>
</newbornBackstoryFilter>
```
</td><td>
종족 신생아에게 적용할 backstory filter를 덮어씁니다.
</td></tr>
<tr><td>

```xml
<childBackstoryFilter>
  <li>
    <categories>
      <li>CommonAlienCategory</li>
    </categories>
    <commonality>0.75</commonality>
  </li>
  <li>
    <categories>
      <li>UncommonAlienCategory</li>
    </categories>
    <commonality>0.25</commonality>
  </li>
</childBackstoryFilter>
```
</td><td>
종족의 Baby가 Child로 자랄 때 사용할 backstory filter를 덮어씁니다.<br/><br/>
이 값은 바닐라 <code>HumanlikeChild</code>가 사용하는 <code>LifeStageWorker_HumanlikeChild</code>를 쓸 때만 적용됩니다.
</td></tr>
<tr><td>

```xml
<adultBackstoryFilter>
  <li>
    <categories>
      <li>CommonAlienCategory</li>
    </categories>
    <commonality>0.75</commonality>
  </li>
  <li>
    <categories>
      <li>UncommonAlienCategory</li>
    </categories>
    <commonality>0.25</commonality>
  </li>
</adultBackstoryFilter>
```
</td><td>
종족의 Child가 Teenager로 자랄 때 사용할 backstory filter를 덮어씁니다.<br/><br/>
이 값은 바닐라 <code>HumanlikeTeenager</code>가 사용하는 <code>LifeStageWorker_HumanlikeAdult</code>를 쓸 때만 적용됩니다.
</td></tr>
<tr><td>

```xml
<adultVatBackstoryFilter>
  <li>
    <categories>
      <li>CommonAlienCategory</li>
    </categories>
    <commonality>0.75</commonality>
  </li>
  <li>
    <categories>
      <li>UncommonAlienCategory</li>
    </categories>
    <commonality>0.25</commonality>
  </li>
</adultVatBackstoryFilter>
```
</td><td>
종족 구성원이 Growth Vat에서 생산될 때 사용할 backstory filter를 덮어씁니다.
</td></tr>
</tbody>
</table>

### StatPart_Age Override

`StatDef`에서 `StatPart_Age` 노드가 사용하는 나이 곡선은 <code>ageStatOverrides</code> 노드를 통해 덮어쓸 수 있으며, 이는 아래처럼 <code>generalSettings</code> 바로 안에 들어갑니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <generalSettings>
    <ageStatOverrides>

      <!-- Individual StatDef overrides here -->

    </ageStatOverrides>
  </generalSettings>
</AlienRace.ThingDef_AlienRace>
```

`StatPart_Age` 컴포넌트를 가진 `StatDef`라면 모드에서 추가한 것이든 이 방식으로 덮어쓸 수 있습니다. 아래는 그런 바닐라 `StatDef`와 인간 기본 곡선 예시입니다.

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<WorkSpeedGlobal>
  <useBiologicalYears>true</useBiologicalYears>
  <curve>
    <points>
      <li>(4,0.2)</li>
      <li>(12,0.8)</li>
      <li>(18,1)</li>
    </points>
  </curve>
</WorkSpeedGlobal>
```
</td><td>
아동은 보통 성인보다 작업 속도가 훨씬 느립니다.
</td></tr>
<tr><td>

```xml
<ShootingAccuracyChildFactor MayRequire="Ludeon.RimWorld.Biotech">
  <useBiologicalYears>true</useBiologicalYears>
  <curve>
    <points>
      <li>(4,0.95)</li>
      <li>(12,0.98)</li>
      <li>(13,1)</li>
    </points>
  </curve>
</ShootingAccuracyChildFactor>
```
</td><td>
아동은 사격 정확도가 약간 낮습니다. 이 `StatDef`는 Biotech 전용이므로 <code>MayRequire</code> 속성을 붙여야 하며, 그렇지 않으면 Biotech가 없을 때 오류가 발생합니다.
</td></tr>
<tr><td>

```xml
<MarketValue>
  <useBiologicalYears>true</useBiologicalYears>
  <curve>
    <points>
      <li>(3,0.5)</li>
      <li>(13,0.9)</li>
      <li>(18,1)</li>
    </points>
  </curve>
</MarketValue>
```
</td><td>
아동은 보통 식민지 부 가치나 노예상 기준 가치가 더 낮습니다.
</td></tr>
<tr><td>

```xml
<MeleeHitChance>
  <useBiologicalYears>true</useBiologicalYears>
  <curve>
    <points>
      <li>(4,0.05)</li>
      <li>(12,0.8)</li>
      <li>(13,1)</li>
    </points>
  </curve>
</MeleeHitChance>
```
</td><td>
아동은 근접 명중률에 큰 페널티를 받습니다.
</td></tr>
<tr><td>

```xml
<AimingDelayFactor>
  <useBiologicalYears>true</useBiologicalYears>
  <curve>
    <points>
      <li>(4,1.8)</li>
      <li>(12,1.1)</li>
      <li>(13,1)</li>
    </points>
  </curve>
</AimingDelayFactor>
```
</td><td>
아동은 원거리 무기를 성인보다 훨씬 느리게 사용합니다.
</td></tr>
<tr><td>

```xml
<ImmunityGainSpeed>
  <curve>
    <points>
      <li>(0.65,1)</li>
      <li>(0.8,0.95)</li>
      <li>(1.0,0.9)</li>
      <li>(1.2,0.8)</li>
      <li>(1.5,0.5)</li>
    </points>
  </curve>
</ImmunityGainSpeed>
```
</td><td>
노년 폰은 면역 획득 속도가 크게 낮아져 질병에 더 취약해집니다. 참고로 이것은 유일하게 `biologicalYears`를 사용하지 않는 바닐라 `StatDef`입니다. 인간형뿐 아니라 동물에게도 쓰이기 때문이며, 왼쪽 값은 종족 기대 수명에 대한 비율입니다.
</td></tr>
<tr><td>

```xml
<ArrestSuccessChance>
  <useBiologicalYears>true</useBiologicalYears>
  <curve>
    <points>
      <li>(3, 0.05)</li>
      <li>(13, 0.8)</li>
      <li>(18, 1)</li>
    </points>
  </curve>
</ArrestSuccessChance>
```
</td><td>
아동은 다른 개체를 체포할 확률이 크게 낮습니다.
</td></tr>
</tbody>
</table>

### 번식 설정

아래 설정은 <code>generalSettings</code> 안의 <code>reproduction</code> 태그에 적습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <reproduction>
        <!-- Reproduction settings are listed here -->
      </reproduction>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

별도 언급이 없다면 아래 설정은 모두 선택 사항입니다.

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<childKindDef>AlienColonist</childKindDef>
```
</td><td>
종족 신생아가 사용할 <code>PawnKindDef</code>를 덮어씁니다.<br/><br/>
기본적으로 Biotech는 출생 시 어머니의 <code>PawnKindDef</code>를 사용합니다.
</td></tr>
<tr><td>

```xml
<maleFertilityAgeFactor>
  <points>
    <li>(14, 0)</li>
    <li>(18, 1)</li>
    <li>(50, 1)</li>
    <li>(90, 0)</li>
  </points>
</maleFertilityAgeFactor>
```
</td><td>
종족 남성 구성원의 생식력을 설정합니다.<br/><br/>
인간 기본값은 예시에 나온 그대로입니다.
</td></tr>
<tr><td>

```xml
<femaleFertilityAgeFactor>
  <points>
    <li>(14, 0)</li>
    <li>(20, 1)</li>
    <li>(28, 1)</li>
    <li>(35, 0.5)</li>
    <li>(40, 0.1)</li>
    <li>(45, 0.02)</li>
    <li>(50, 0)</li>
  </points>
</femaleFertilityAgeFactor>
```
</td><td>
종족 여성 구성원의 생식력을 설정합니다.<br/><br/>
인간 기본값은 예시에 나온 그대로입니다.
</td></tr>
<tr><td>

```xml
<hybridSpecific>

  <!-- single outcome -->
  <li>
    <partnerRace>BlueAlien</partnerRace>
    <childKindDef>BlueHybrid</childKindDef>
  </li>

  <!-- multiple outcomes -->
  <li>
    <partnerRace>GreenAlien</partnerRace>
    <probability>100</probability>
    <childKindDef>GreenHybrid</childKindDef>
  </li>
  <li>
    <partnerRace>GreenAlien</partnerRace>
    <probability>50</probability>
    <childKindDef>YellowHybrid</childKindDef>
  </li>

</hybridSpecific>
```
</td><td>
종족의 어머니가 지정한 종족의 아버지와 아이를 가졌을 때 사용할 <code>PawnKindDef</code>를 지정합니다.<br/><br/>
<code>probability</code>는 선택적 가중치 값이며, 특정 아버지 종족에 대해 가능한 <code>childKindDef</code>가 여러 개일 때 각 결과의 확률을 조정하는 데 사용합니다.
</td></tr>
<tr><td>

```xml
<fertilizingGender>Male</fertilizingGender>
```
</td><td>
번식 시 종족의 어떤 성별이 수정 역할을 담당하는지 설정합니다. 값은 <code>Male</code>, <code>Female</code>, <code>Either</code> 중 하나입니다.<br/><br/>
기본값은 <code>Male</code>입니다.
</td></tr>
<tr><td>

```xml
<gestatingGender>Female</gestatingGender>
```
</td><td>
번식 시 종족의 어떤 성별이 임신/임신 유지 역할을 담당하는지 설정합니다. 값은 <code>Male</code>, <code>Female</code>, <code>Either</code> 중 하나입니다.<br/><br/>
기본값은 <code>Female</code>입니다.
</td></tr>
</tbody>
</table>
