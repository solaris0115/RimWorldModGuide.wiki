*(이 문서는 [[일반 설정|General-Settings]]의 하위 페이지입니다.)*

**RimWorld / Alien Races 1.4 전용** - 이 기능은 RimWorld 1.3 이하에서는 사용할 수 없습니다.

Extension Graphics는 [[신체 애드온|Body-Addons]]에서 쓰이던 기존 <code>hediffGraphics</code> 대체 텍스처를 확장한 기능으로, [트리 구조](https://en.wikipedia.org/wiki/Tree_structure)를 사용해 매우 다양한 조건별 대체 그래픽을 지정할 수 있게 해 줍니다.

## 기본 구조

Extension Graphics는 주로 [Body Addons](https://github.com/erdelf/AlienRaces/wiki/Body-Addons)에서 사용되며, 여기서 기존의 <code>hediffGraphics</code> 옵션을 대체합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <alienPartGenerator>
        <bodyAddons>
          <li>
            <path>Path/To/Base/Texture</path>
            <!-- Extension Graphics settings here -->
          </li>
        </bodyAddons>
      </alienPartGenerator>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

Extension Graphics는 [[그래픽 경로|Graphic-Paths]] 필드에서 단순 경로 문자열 대신 사용할 수도 있습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <graphicPaths>
      <body>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </body>
      <bodyMasks>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </bodyMasks>
      <head>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </head>
      <headMasks>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </headMasks>
      <skeleton>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </skeleton>
      <skull>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </skull>
      <stump>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </stump>
      <swaddle>
        <path>Base/Texture/Path</path>
        <!-- Extension Graphics settings here -->
      </swaddle>
    </graphicPaths>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

**Extension Graphics를 사용할 경우, Graphic Paths에 지정하는 경로는 폴더 경로가 아니라 파일 경로여야 한다는 점에 유의하세요.** 예를 들어 <code>Path/To/Folder/</code>가 아니라 <code>Path/To/Folder/SpecificHead</code>처럼 써야 합니다. 또한 머리나 몸체 그래픽에는 접두사가 자동으로 붙지 않습니다. 즉 <code>Path/To/Folder/CustomAlienBody</code>가 아니라 <code>Path/To/Folder/Naked_CustomAlienBody</code>처럼 정확히 써야 합니다.

## 기본 설정

아래 설정은 루트 레벨 태그에서만 사용할 수 있습니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<debug>true</debug>
```
</td><td>
<code>true</code>
</td><td>
지정한 노드의 디버깅을 켭니다. 활성화하면 몇 개의 variant가 로드됐는지 같은 각종 정보가 로그에 기록됩니다.
</td></tr>
<tr><td>

```xml
<linkVariantIndexWithPrevious>
  true
</linkVariantIndexWithPrevious>
```
</td><td>
<code>false</code>
</td><td>
활성화되어 있고 이 노드에 variant 텍스처가 하나 이상 있으면, 실제로 사용할 variant는 목록에서 바로 앞에 있는 노드와 같은 인덱스로 맞춰집니다. 귀나 뿔처럼 짝을 이루는 BodyAddon의 variant를 맞출 때 유용합니다.<br/><br/>

Body Addons에서는 목록 항목 순서대로 처리됩니다. Graphics Paths에서는 아래 순서대로 처리됩니다.<br/><br/>

<code>body &gt; bodyMasks &gt; skeleton &gt; head &gt; headMasks &gt; skull &gt; stump &gt; swaddle</code>
</td></tr>
<tr><td>

```xml
<drawSize>(1.0,1.0)</drawSize>
```
</td><td>
<code>(1.0,1.0)</code>
</td><td>
이 그래픽의 draw size를 타일 단위로 설정합니다.
</td></tr>
<tr><td>

```xml
<drawSizePortrait>(0.0,0.0)</drawSizePortrait>
```
</td><td>
<code>(0.0,0.0)</code>
</td><td>
이 그래픽이 초상화에 사용될 때의 draw size를 설정합니다. 기본값이거나 `(0,0)`으로 두면 일반 <code>drawSize</code>를 사용합니다.
</td></tr>
</table>

## 텍스처 경로

아래 옵션들은 [[신체 애드온|Body-Addons]]과 비슷한 방식으로 지정할 수 있습니다. 단, Extension Graphics에서는 텍스처 경로가 *반드시* 필요한 것은 아닙니다. 어떤 노드에 경로를 지정하지 않으면 자동으로 한 단계 위로 올라가 거기서 유효한 그래픽을 계속 찾습니다.

```xml
<path>Path/To/Texture/MyBodyAddon</path>
```

이 방식은 <code>Graphic_Multi</code> 로더를 사용하므로 텍스처는 방향별 파일을 전제로 합니다. 로더는 <code>_north</code>, <code>_south</code>, <code>_east</code>, <code>_west</code>가 붙은 파일을 찾으며, <code>_west</code>가 없으면 <code>_east</code> 텍스처를 자동으로 좌우 반전해 사용합니다.<br/><br/>

BodyAddon용 variant 텍스처는 아래처럼 파일명 뒤에 숫자를 붙이는 식으로 간단히 추가할 수 있습니다.

```
MyBodyAddon_north.png
MyBodyAddon1_north.png
MyBodyAddon2_north.png
MyBodyAddon3_north.png
etc.
```

컬러 마스크도 표준 `Graphic_Multi` 마스크 명명 규칙을 사용해 함께 쓸 수 있습니다.

```
MyBodyAddon_northm.png
MyBodyAddon1_northm.png
MyBodyAddon2_northm.png
MyBodyAddon3_northm.png
etc.
```

모든 Extension Graphics는 단일 컬러 마스크와 이중 컬러 마스크를 모두 지원합니다. 채널의 <code>first</code> 색상에는 빨강(<code>#FF0000</code>), <code>second</code> 색상에는 초록(<code>#00FF00</code>), 색을 적용하지 않는 부분에는 검정(<code>#000000</code>)을 사용합니다.

## 중첩 설정

**RimWorld 1.5+ 전용** - RimWorld 1.4용 Extension Graphics 구문은 아래의 Legacy Nested Settings를 참고하세요.

아래 설정은 모두 선택 사항이며, <code>extendedGraphics</code> 노드 안에서 사용하거나 그 아래 어느 노드에든 중첩해서 넣을 수 있습니다.

```xml
<bodyAddons>
  <li>
    <path>Path/To/Base/Texture</path>
    <extendedGraphics>
      <!-- Nested settings go here -->
    <extendedGraphics>
  </li>
</bodyAddons>
```
or
```xml
<bodyAddons>
  <li>
    <path>Path/To/Base/Texture</path>
    <extendedGraphics>
      <BodyType For="Hulk">
        <path>Path/To/Hulk/Textures</path>
        <extendedGraphics>
          <!-- Further nested settings go here -->
        </extendedGraphics>
      </BodyType>
    <extendedGraphics>
  </li>
</bodyAddons>
```

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<Hediff For="BionicTail">Path/To/Texture</Hediff>
```
*or*
```xml
<Hediff For="BionicTail">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Hediff>
```
</td><td>
지정한 <code>HediffDef</code>가 폰에게 있으면 이 대체 그래픽을 사용합니다. 루트 노드에 <code>bodyPart</code>가 지정되어 있다면, 해당 Hediff도 연결된 신체 부위에 있어야만 이 조건이 발동합니다.<br/><br/>

참고: 빠진 신체 부위를 기준으로 사용할 경우, 이 항목은 중첩 그래픽의 첫 단계에 있어야 합니다.
</td></tr>
<tr><td>

```xml
<Severity For="0.5">Path/To/Alternate/Texture</Severity>
```
*or*
```xml
<Severity For="0.5">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Severity>
```
</td><td>
상위 Hediff의 severity가 지정한 값 이상이면 이 대체 그래픽을 사용합니다. 계층 구조상 앞에서 Hediff가 이미 지정돼 있어야만 작동합니다.
</td></tr>
<tr><td>

```xml
<Gender For="Female">Path/To/Alternate/Texture</Gender>
```
*or*
```xml
<Gender For="Female">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Gender>
```
</td><td>
폰의 성별이 지정한 값과 일치하면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<BodyType For="Hulk">Path/To/Alternate/Texture</BodyType>
```
*or*
```xml
<BodyType For="Hulk">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</BodyType>
```
</td><td>
폰이 지정한 <strong>BodyTypeDef</strong>를 가지고 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<HeadType For="Male_AverageNormal">Path/To/Alternate/Texture</HeadType>
```
*or*
```xml
<HeadType For="Male_AverageNormal">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</HeadType>
```
</td><td>
폰이 지정한 <strong>HeadTypeDef</strong>를 가지고 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<Backstory For="AlienMutant">Path/To/Alternate/Texture</Backstory>
```
*or*
```xml
<Backstory For="AlienMutant">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Backstory>
```
</td><td>
폰이 지정한 <code>BackstoryDef</code>를 가지고 있으면 이 대체 그래픽을 사용합니다. Alien Races로 만든 것만이 아니라 어떤 <strong>BackstoryDef</strong>든 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<Trait For="Beautiful">Path/To/Alternate/Texture</Trait>
```
*or*
```xml
<Trait For="Beautiful">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Trait>
```
</td><td>
폰이 지정한 Trait를 가지고 있으면 이 대체 그래픽을 사용합니다. 값으로는 <code>TraitDef</code>의 <code>defName</code>이나, 스펙트럼 특성의 경우 degreeData의 label을 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<Age For="HumanlikeChild">Path/To/Alternate/Texture</Age>
```
*or*
```xml
<Age For="HumanlikeChild">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Age>
```
</td><td>
폰이 현재 지정한 <code>LifeStageDef</code> 상태에 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<Damage For="0.5">Path/To/Alternate/Texture</Damage>
```
</td><td>
폰의 <code>bodyPart</code>가 지정한 체력 수준 이하라면 이 대체 그래픽을 사용합니다. 이 조건은 루트 태그에 <code>bodyPart</code>가 지정돼 있어야 하며, 항목은 <strong>오름차순</strong>으로 적어야 합니다.
</td></tr>
<tr><td>


```xml
<Need>
  <need>Food</need>
  <level>0.5</level>
  <percentage>true</percentage>
</Need>
```
</td><td>
폰의 <code>Need</code>가 지정한 수준 이상이면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<Mood>ABOUT_TO_BREAK, ON_EDGE, STRESSED, BAD, NEUTRAL, CONTENT, HAPPY</Mood>
```
</td><td>
폰의 <code>Mood</code>가 지정한 수준 중 하나에 해당하면 이 대체 그래픽을 사용합니다.
예시에는 가능한 모든 값이 들어 있으며, <code>BAD</code>는 앞의 세 가지를 묶어 쓰는 축약형입니다.
</td></tr>
<tr><td>

```xml
<Race For="MyAlienRace">Path/To/Alternate/Texture</Race>
```
*or*
```xml
<Race For="MyAlienRace">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Race>
```
</td><td>
폰이 지정한 종족이면 이 대체 텍스처를 사용합니다. Universal Body Addon에서 특히 유용합니다.
</td></tr>
<tr><td>

```xml
<Gene For="Robust">Path/To/Alternate/Texture</Gene>
```
*or*
```xml
<Gene For="Robust">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Gene>
```
</td><td>
<strong>Biotech DLC 전용</strong><br/><br/>
폰이 지정한 유전자를 가지고 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<Mutant For="Shambler">Path/To/Alternate/Texture</Mutant>
```
*or*
```xml
<Mutant For="Shambler">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</Mutant>
```
</td><td>
<strong>Anomaly DLC 전용</strong><br/><br/>
폰이 지정한 `MutantDef`(예: ghoul, shambler, awoken corpse)라면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<CreepForm For="LeatheryStranger">Path/To/Alternate/Texture</CreepForm>
```
*or*
```xml
<CreepForm For="LeatheryStranger">
  <path>Path/To/Alternate/Texture</path>
  <!-- nested settings can go here -->
</CreepForm>
```
</td><td>
<strong>Anomaly DLC 전용</strong><br/><br/>
폰이 지정한 `CreepJoinerFormKind`라면 이 대체 그래픽을 사용합니다.
</td></tr>
</tbody>
</table>

이제 우선순위는 별도로 명시하지 않고 암묵적으로 처리됩니다. 모든 중첩 설정은 적힌 순서대로 검사되며, 가장 먼저 조건을 만족한 항목이 사용됩니다.

## 예시

위 설정들을 조합하면 대체 텍스처 트리를 통째로 구성할 수 있습니다.

예를 들어, 아래 <code>BodyAddon</code>은 닭 같은 꼬리를 가진 종족에 사용할 수 있습니다.

```xml
<bodyAddons>
  <li>
    <path>ChickenRace/Pawn/Tail/DefaultTail</path>
    <bodyPart>Tail</bodyPart>

    <Gender For="Male">
      <path>ChickenRace/Pawn/Tail/RoosterTail</path>
      <Body For="Hulk">
        <path>ChickenRace/Pawn/Tail/GiantRoosterTail</path>
        <Hediff For="ToxicBuildup">ChickenRace/Pawn/Tail/GiantIrradiatedRoosterTail</Hediff>
        <Hediff For="GoJuice">ChickenRace/Pawn/Tail/GiantSuperRoosterTail</Hediff>
      </Body>
    </Gender>
    <Gender For="Female">
      <path>ChickenRace/Pawn/Tail/HenTail</path>
      <Body For="Thin">ChickenRace/Pawn/Tail/SkinnyHenTail</Body>
      <Trait For="Beautiful">ChickenRace/Pawn/Tail/GorgeousHenTail</Trait>
    </Gender>
  </li>
</bodyAddons>
```

## 레거시 중첩 설정

**RimWorld 1.4 이하 전용** - 최신 방식과 달리, 레거시 Extension Graphics는 메인 태그 안에 바로 넣는 방식이었습니다.


```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <alienPartGenerator>
        <bodyAddons>
          <li>
            <path>Path/To/Base/Texture</path>
            <!-- Legacy nested graphics settings here -->
          </li>
        </bodyAddons>
      </alienPartGenerator>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<hediffGraphics>
  <MyHediffDefName>Path/To/Alternate/Texture</MyHediffDefName>
</hediffGraphics>
```
*or*
```xml
<hediffGraphics>
  <MyHediffDefName>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </MyHediffDefName>
</hediffGraphics>
```
</td><td>
지정한 <code>HediffDef</code>가 폰에게 있으면 이 대체 그래픽을 사용합니다. 루트 노드에 <code>bodyPart</code>가 지정되어 있다면, 해당 Hediff도 연결된 신체 부위에 있어야만 이 조건이 발동합니다.<br/><br/>

참고: 빠진 신체 부위용 Hediff를 기준으로 쓸 경우, 루트 바로 아래 첫 번째 subgraphics 단계에 있어야 합니다.
</td></tr>
<tr><td>

```xml
<hediffGraphics>
  <MyHediffDefName>
    <path>Path/To/Alternate/Texture</path>
    <severity>
      <a0.50>Path/To/Alternate/Severity/Texture</a0.50>
      <a0.25>
        <path>Path/To/Another/Alternate/Severity/Texture</path>
        <!-- nested settings can go here -->
      </a0.25>
    </severity>
  </MyHediffDefName>
</hediffGraphics>
```
</td><td>
추가로 <code>severity</code> 필드를 사용하면, 지정한 <code>HediffDef</code>의 severity에 따라 다른 대체 텍스처를 지정할 수 있습니다. 이 설정은 `hediffGraphics` 아래 subgraphic으로만 사용할 수 있습니다. Hediff의 severity가 지정한 값 이상일 때 해당 텍스처가 사용되며, 항목은 <strong>내림차순</strong>으로 적어야 합니다.<br/><br/>

참고: severity 값 태그의 첫 글자는 XML 태그 이름 규칙 때문에 반드시 문자여야 하며, 실제 처리 시에는 버려집니다.
</td></tr>
<tr><td>

```xml
<genderGraphics>
  <Female>Path/To/Alternate/Texture</Female>
</genderGraphics>
```
*or*
```xml
<genderGraphics>
  <Female>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Female>
</genderGraphics>
```
</td><td>
폰의 성별이 지정한 값과 일치하면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<bodytypeGraphics>
  <Hulk>Path/To/Alternate/Texture</Hulk>
</bodytypeGraphics>
```
*or*
```xml
<bodytypeGraphics>
  <Hulk>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Hulk>
</bodytypeGraphics>
```
</td><td>
폰이 지정한 <strong>BodyTypeDef</strong>를 가지고 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<headtypeGraphics>
  <Male_AverageNormal>Path/To/Alternate/Texture</Male_AverageNormal>
</headtypeGraphics>
```
*or*
```xml
<headtypeGraphics>
  <Male_AverageNormal>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Male_AverageNormal>
</headtypeGraphics>
```
</td><td>
폰이 지정한 <strong>HeadTypeDef</strong>를 가지고 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<backstoryGraphics>
  <MyCustomBackstoryDefName>Path/To/Alternate/Texture</MyCustomBackstoryDefName>
</backstoryGraphics>
```
*or*
```xml
<backstoryGraphics>
  <MyCustomBackstoryDefName>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </MyCustomBackstoryDefName>
</backstoryGraphics>
```
</td><td>
폰이 지정한 <code>BackstoryDef</code>를 가지고 있으면 이 대체 그래픽을 사용합니다. Alien Races로 만든 것만이 아니라 어떤 <strong>BackstoryDef</strong>든 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<traitGraphics>
  <Beautiful>Path/To/Alternate/Texture</Beautiful>
</traitGraphics>
```
*or*
```xml
<traitGraphics>
  <Beautiful>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Beautiful>
</traitGraphics>
```
</td><td>
폰이 지정한 Trait를 가지고 있으면 이 대체 그래픽을 사용합니다. 값으로는 <code>TraitDef</code>의 <code>defName</code>이나, 스펙트럼 특성의 경우 degreeData의 label을 사용할 수 있습니다.
</td></tr>
<tr><td>

```xml
<ageGraphics>
  <HumanlikeAdult>Path/To/Alternate/Texture</HumanlikeAdult>
</ageGraphics>
```
*or*
```xml
<ageGraphics>
  <HumanlikeAdult>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </HumanlikeAdult>
</ageGraphics>
```
</td><td>
폰이 현재 지정한 <code>LifeStageDef</code> 상태에 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<damageGraphics>
  <a5>Path/To/Alternate/Texture</a5>
  <a10>
    <path>Path/To/Another/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </a10>
</damageGraphics>
```
</td><td>
폰의 <code>bodyPart</code>가 지정한 체력 수준 이하라면 이 대체 그래픽을 사용합니다. 이 조건은 루트 태그에 <code>bodyPart</code>가 지정돼 있어야 하며, 항목은 <strong>오름차순</strong>으로 적어야 합니다.<br/><br/>

참고: severity 값 태그의 첫 글자는 XML 태그 이름 규칙 때문에 반드시 문자여야 하며, 실제 처리 시에는 버려집니다.
</td></tr>
<tr><td>

```xml
<geneGraphics>
  <CustomGene>Path/To/Alternate/Texture</CustomGene>
  <AnotherCustomGene>
    <path>Path/To/Another/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </AnotherCustomGene>
</geneGraphics>
```
</td><td>
<strong>Biotech DLC 전용</strong><br/><br/>
폰이 지정한 유전자를 가지고 있으면 이 대체 그래픽을 사용합니다.
</td></tr>
<tr><td>

```xml
<prioritization>
  <li>Severity</li>
  <li>Hediff</li>
  <li>Gender</li>
  <li>Bodytype</li>
  <li>Headtype</li>
  <li>Backstory</li>
  <li>Trait</li>
  <li>Age</li>
  <li>Damage</li>
  <li>Gene</li>
</prioritization>
```
</td><td>
지정하면 대체 그래픽 노드를 검사하는 순서를 덮어씁니다. 예시에 나온 순서가 기본 순서이며, 어떤 노드에서 우선순위를 바꿔도 그 아래 중첩된 자식 노드들의 우선순위까지 함께 바뀌지는 않습니다.<br/><br/>

참고: 어떤 대체 그래픽 타입을 목록에서 빼면, 그 타입은 아예 검사되지 않습니다.
</td></tr>
</tbody>
</table>

## 예시

위 설정들을 조합하면 대체 텍스처 트리를 통째로 구성할 수 있습니다.

예를 들어, 아래 <code>BodyAddon</code>은 닭 같은 꼬리를 가진 종족에 사용할 수 있습니다.

```xml
<bodyAddons>
  <li>
    <path>ChickenRace/Pawn/Tail/DefaultTail</path>
    <bodyPart>Tail</bodyPart>

    <genderGraphics>
      <Male>
        <path>ChickenRace/Pawn/Tail/RoosterTail</path>
        <bodytypeGraphics>
          <Hulk>
            <path>ChickenRace/Pawn/Tail/GiantRoosterTail</path>
            <hediffGraphics>
              <ToxicBuildup>ChickenRace/Pawn/Tail/GiantIrradiatedRoosterTail</ToxicBuildup>
              <GoJuice>ChickenRace/Pawn/Tail/GiantSuperRoosterTail</GoJuice>
            </hediffGraphics>
          </Hulk>
        </bodytypeGraphics>
      </Male>
      <Female>
        <path>ChickenRace/Pawn/Tail/HenTail</path>
        <bodytypeGraphics>
          <Thin>ChickenRace/Pawn/Tail/SkinnyHenTail</Thin>
        </bodytypeGraphics>
        <traitGraphics>
          <Beautiful>ChickenRace/Pawn/Tail/GorgeousHenTail</Beautiful>
        </traitGraphics>
      </Female>
    </genderGraphics>
  </li>
</bodyAddons>
```

## 레거시 예시

아래는 RimWorld 1.4용 예시입니다.

```xml
<bodyAddons>
  <li>
    <path>ChickenRace/Pawn/Tail/DefaultTail</path>
    <bodyPart>Tail</bodyPart>

    <genderGraphics>
      <Male>
        <path>ChickenRace/Pawn/Tail/RoosterTail</path>
        <bodytypeGraphics>
          <Hulk>
            <path>ChickenRace/Pawn/Tail/GiantRoosterTail</path>
            <hediffGraphics>
              <ToxicBuildup>ChickenRace/Pawn/Tail/GiantIrradiatedRoosterTail</ToxicBuildup>
              <GoJuice>ChickenRace/Pawn/Tail/GiantSuperRoosterTail</GoJuice>
            </hediffGraphics>
          </Hulk>
        </bodytypeGraphics>
      </Male>
      <Female>
        <path>ChickenRace/Pawn/Tail/HenTail</path>
        <bodytypeGraphics>
          <Thin>ChickenRace/Pawn/Tail/SkinnyHenTail</Thin>
        </bodytypeGraphics>
        <traitGraphics>
          <Beautiful>ChickenRace/Pawn/Tail/GorgeousHenTail</Beautiful>
        </traitGraphics>
      </Female>
    </genderGraphics>
  </li>
</bodyAddons>
```
