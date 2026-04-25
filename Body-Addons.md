*(이 문서는 [[일반 설정|General-Settings]]의 하위 페이지입니다.)*

BodyAddons는 종족 구성원에게 특징적인 귀, 꼬리, 뿔, 기타 눈에 보이는 신체 요소를 추가로 렌더링할 때 사용합니다. 이 기능은 프레임워크 초기 버전의 꼬리 렌더러를 확장한 것입니다.

BodyAddons는 <code>alienPartGenerator</code> 안의 <code>bodyAddons</code> 태그에 나열합니다.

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

BodyAddon은 각각 하나의 <code>&lt;li&gt;</code> 태그로 만들면 되며, 개수에는 제한이 없습니다.

```xml
<bodyAddons>
  <li>
    <!-- Settings for first BodyAddon -->
  </li>
  <li>
    <!-- Settings for second BodyAddon -->
  </li>
  <li>
    <!-- Settings for third BodyAddon, and so on... -->
  </li>
</bodyAddons>
```

## 기본 설정

### 텍스처 경로 (필수)

```xml
<path>Path/To/Texture/MyBodyAddon</path>
```

BodyAddon 텍스처 경로를 설정합니다. 이 기능은 <code>Graphic_Multi</code> 로더를 사용하므로 텍스처는 방향별 파일을 전제로 합니다. 로더는 <code>_north</code>, <code>_south</code>, <code>_east</code>, <code>_west</code>가 붙은 파일을 찾으며, <code>_west</code>가 없으면 <code>_east</code> 텍스처를 자동으로 좌우 반전해 사용합니다. 이것이 BodyAddon에서 유일한 필수 필드입니다.<br/><br/>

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

BodyAddon은 단일 컬러 마스크와 이중 컬러 마스크를 모두 지원합니다. 채널의 <code>first</code> 색상에는 빨강(<code>#FF0000</code>), <code>second</code> 색상에는 초록(<code>#00FF00</code>), 색을 적용하지 않는 부분에는 검정(<code>#000000</code>)을 사용합니다.

### 렌더링 조건

**RimWorld 1.5+ 전용** - RimWorld 1.5 이전 버전용 옵션은 아래 Legacy Optional Settings를 참고하세요.

아래 옵션은 적용하고 싶은 BodyAddon의 `<conditions>` 태그 안에 넣어야 합니다.

```xml
<bodyAddons>
  <li>
    <path>Path/To/Base/Texture</path>
    <conditions>
      <!-- Body Addon conditions here -->
    </conditions>
  </li>
</bodyAddons>
```

<table>
<thead>
<tr><th align="left">조건</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<BodyPart>
  <bodyPart>Alien_Tail</bodyPart>
  <drawWithoutPart>false</drawWithoutPart>
</BodyPart>
```
or
```xml
<BodyPart>
  <bodyPartLabel>left horn</bodyPartLabel>
  <drawWithoutPart>false</drawWithoutPart>
</BodyPart>
```
</td><td>
지정한 신체 부위가 존재하고 파괴되지 않았을 때만 이 애드온을 그립니다. <code>drawWithoutPart</code>의 기본값은 <code>false</code>입니다.
</td></tr>
<tr><td>

```xml
<RotStage>Fresh,Rotting,Dessicated</RotStage>
```
</td><td>
지정한 rot stage에서만 이 애드온을 그립니다. <code>Fresh,Rotting</code>으로 두면 예전의 <code>drawnDesiccated=false</code>와 같은 동작을 재현할 수 있습니다.
</td></tr>
<tr><td>

```xml
<Drafted>true</Drafted>
```
</td><td>
지정한 드래프트 상태일 때만 이 애드온을 그립니다. 기본적으로는 드래프트 여부와 관계없이 둘 다 그립니다.
</td></tr>
<tr><td>

```xml
<Job>LayDown</Job>
```
</td><td>
폰이 지정한 `JobDef`를 실제로 수행 중일 때만 이 애드온을 그립니다.
</td></tr>
<tr><td>

```xml
<Moving>false</Moving>
```
</td><td>
폰이 지정한 이동 상태일 때만 이 애드온을 그립니다. 기본적으로는 이동 여부와 관계없이 둘 다 그립니다.
</td></tr>
<tr><td>

```xml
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
```
</td><td>
지정한 신체 부위 그룹을 덮는 의류를 입고 있거나, 지정한 apparel 태그를 가진 의류를 입고 있으면 이 BodyAddon을 숨깁니다.
</td></tr>
<tr><td>

```xml
<ApparelDef>
  <apparel>Apparel_Tribalwear</apparel>
  <stuff>Leather_Human</stuff>
</ApparelDef>
```
</td><td>
지정한 의류 `ThingDef`를 입고 있을 때만 이 BodyAddon을 그립니다. 필요하다면 지정한 <code>stuff</code> `ThingDef`까지 함께 조건으로 걸 수 있습니다.
</td></tr>
<tr><td>

```xml
<Posture>
  <drawnStanding>false</drawnStanding>
  <drawnLaying>false</drawnLaying>
  <drawnInBed>false</drawnInBed>
</Posture>
```
</td><td>
지정한 자세에서 이 BodyAddon을 그릴지 여부를 정합니다. 이 태그를 사용하는 경우, 모든 값의 기본값은 <code>false</code>입니다.<br/><br/>
참고: <code>Posture</code> 태그가 없으면, <code>alignWithHead</code>가 true인 BodyAddon은 침대에서도 그려지고 나머지는 침대에서 그려지지 않습니다. 모든 애드온은 서 있는 상태와 누운 상태에서는 그려집니다. 따라서 일반적인 동작을 바꾸고 싶을 때만 <code>Posture</code>를 쓰는 편이 좋습니다.
</td></tr>
<tr><td>

```xml
<Damage>1.0</Damage>
```
</td><td>
연결된 신체 부위의 체력이 지정한 기준 이하일 때만 이 BodyAddon을 그립니다. <code>1.0</code>은 건강한 부위를, <code>0.0</code>은 파괴된 부위를 의미합니다. 이 조건은 <code>BodyPart</code>가 지정돼 있어야만 작동합니다.
</td></tr>
<tr><td>

```xml
<Age>HumanlikeAdult</Age>
```
</td><td>
폰이 지정한 `LifeStageDef` 상태일 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<Hediff>BionicSpine</Hediff>
```
of
```xml
<Hediff>
  <hediff>Burn</hediff>
  <severities>
    <li>5</li>
  </severities>
</Hediff>
```
</td><td>
지정한 `HediffDef`가 폰에게 있을 때만 이 BodyAddon을 그립니다. `BodyPart` 필드가 하나 이상 있으면, 마지막으로 해결된 부위만 기준으로 해당 Hediff를 검사합니다.
</td></tr>
<tr><td>

```xml
<Backstory>AlienHulk</Backstory>
```
</td><td>
폰이 지정한 `BackstoryDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<Gender>Female</Gender>
```
</td><td>
폰의 성별이 지정한 값과 일치할 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<Trait>Psychopath</Trait>
```
</td><td>
폰이 지정한 `TraitDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<BodyType>Hulk</BodyType>
```
</td><td>
폰이 지정한 `BodyTypeDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<HeadType>Male_AverageNormal</HeadType>
```
</td><td>
폰이 지정한 `HeadTypeDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<Gene>Robust</Gene>
```
</td><td>
<strong>Biotech DLC 전용</strong><br/><br/>
폰이 지정한 `GeneDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<Race>MyAlienRace</Race>
```
</td><td>
폰이 지정한 종족일 때만 이 BodyAddon을 그립니다. Universal BodyAddon에서만 작동합니다.
</td></tr>
<tr><td>

```xml
<Mutant>Shambler</Mutant>
```
</td><td>
<strong>Anomaly DLC 전용</strong><br/><br/>
폰이 지정한 `MutantDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
<tr><td>

```xml
<CreepJoinerFormKind>DarkScholar</CreepJoinerFormKind>
```
</td><td>
<strong>Anomaly DLC 전용</strong><br/><br/>
폰이 지정한 `CreepJoinerFormKindDef`를 가지고 있을 때만 이 BodyAddon을 그립니다.
</td></tr>
</tbody>
</table>

이 시스템은 "and" 또는 "or" 조건도 지정할 수 있습니다.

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

또는 항목 하나를 반대로 뒤집는 부정 조건도 사용할 수 있습니다.

```xml
<conditions>
  <Not>
    <Hediff>Cataract</Hediff>
  </Not>
</conditions>
```

### 선택 설정

아래 옵션은 BodyAddon의 <code>li</code> 태그 바로 안에 넣어야 합니다.

```xml
<bodyAddons>
  <li>
    <path>Path/To/Base/Texture</path>

    <!-- Body Addon options here -->

  </li>
</bodyAddons>
```

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<userCustomizable>false</userCustomizable>
```
</td><td>
<code>true</code>
</td><td>
<strong>RimWorld v1.4 이상</strong><br/><br/>

<code>false</code>로 설정하면 해당 BodyAddon은 Ideology 스타일링 스테이션에서 플레이어가 커스터마이즈할 수 없습니다. 보통 variant나 색상 옵션이 전혀 없어서 어차피 커스터마이즈할 수 없는 BodyAddon에만 쓰는 편이 좋습니다.
</td></tr>
<tr><td>

```xml
<allowColorOverride>true</allowColorOverride>
```
</td><td>
<code>false</code>
</td><td>
<strong>RimWorld v1.4 이상</strong><br/><br/>

`true`로 설정하면 플레이어는 Ideology 스타일링 스테이션에서, 이 BodyAddon에 원래 연결된 색상 채널과는 별개로 색을 따로 바꿀 수 있습니다. 기본적으로는 플레이어가 해당 BodyAddon의 색을 바꾸려면 연결된 색상 채널(상황에 따라 피부색, 머리색, 문신색)을 바꿔야 합니다.
</td></tr>
<tr><td>

```xml
<inFrontOfBody>true</inFrontOfBody>
```
</td><td>
<code>false</code>
</td><td>
`true`로 설정하면 기본적으로 이 BodyAddon을 몸체 앞에 렌더링하려고 하며, 폰이 북쪽을 바라볼 때는 뒤로 보냅니다.<br/><br/>
구체적으로는 폰이 남쪽을 볼 때 BodyAddon의 y축 오프셋에 <code>0.3</code>을 더하고, 북쪽을 볼 때는 <code>0.3</code>을 뺍니다.
</td></tr>
<tr><td>

```xml
<layerInvert>false</layerInvert>
```
</td><td>
<code>true</code>
</td><td>
기본적으로 BodyAddon의 y축 오프셋은 폰이 북쪽을 바라볼 때 반전됩니다. 이 값을 <code>false</code>로 두면 y축 오프셋이 반전되지 않습니다.
</td></tr>
<tr><td>

```xml
<layerOffset>0.02</layerOffset>
```
</td><td>
<code>0.0</code>
</td><td>
<strong>RimWorld v1.2 이하 전용</strong><br/><br/>
y축 오프셋을 정밀하게 제어할 수 있게 합니다. RimWorld 1.3 이상에서는 <code>offsets</code> 태그로 대체되었습니다.
</td></tr>
<tr><td>

```xml
<angle>20</angle>
```
</td><td>
<code>0</code>
</td><td>
이 BodyAddon의 회전 오프셋을 설정합니다.<br/><br/>
값은 도 단위이며, 폰의 남쪽과 서쪽 회전에 직접 적용되고 동쪽 회전에서는 좌우 반전되어 적용됩니다.
북쪽 회전에서는 무시됩니다.
</td></tr>
<tr><td>

```xml
<alignWithHead>true</alignWithHead>
```
</td><td>
<code>false</code>
</td><td>
`true`로 설정하면 머리 위치 오프셋을 이 BodyAddon의 렌더 위치에도 더합니다. 따라서 머리 오프셋 값이 달라도 함께 맞춰집니다.
</td></tr>
<tr><td>

```xml
<defaultOffset>Center</defaultOffset>
```
</td><td>
<code>Center</code>
</td><td>
이 BodyAddon에 사용할 기본 오프셋을 설정합니다. 사용 가능한 값은 <code>Center</code> (기본값), <code>Head</code>, <code>Tail</code>입니다.<br /><br />
<code>alignWithHead</code>와 달리, 이 값은 머리 오프셋 변화에 자동 대응하지 않습니다. <code>alignWithHead</code>를 사용할 경우에는 이 값을 <code>Center</code>로 두는 편이 일반적으로 좋습니다.
</td></tr>
<tr><td>

```xml
<drawSize>(1.25,0.8)</drawSize>
```
</td><td>
<code>(1.0,1.0)</code>
</td><td>
이 BodyAddon의 기본 draw size를 타일 단위로 설정합니다.
</td></tr>
<tr><td>

```xml
<drawSizePortrait>
  (1.25,0.8)
</drawSizePortrait>
```
</td><td>
<code>(0.0,0.0)</code>
</td><td>
이 BodyAddon이 초상화(예: 상단 식민지 주민 바)에 그려질 때의 draw size를 설정합니다. 기본값인 <code>Vector2.zero</code>로 두면 일반 <code>drawSize</code>를 사용합니다.
</td></tr>
<tr><td>

```xml
<drawRotated>false</drawRotated>
```
</td><td>
<code>true</code>
</td><td>
기본적으로 BodyAddon은 폰의 각 방향마다 서로 다른 텍스처를 사용합니다. 이 값을 <code>false</code>로 두면 모든 방향에서 북쪽 그래픽만 사용합니다.
</td></tr>
<tr><td>

```xml
<scaleWithPawnDrawsize>
  true
</scaleWithPawnDrawsize>
```
</td><td>
<code>false</code>
</td><td>
활성화하면 이 BodyAddon의 draw size에 종족의 <code>customDrawSize</code>, <code>customHeadDrawSize</code>, <code>customPortraitDrawSize</code>, <code>customPortraitHeadDrawSize</code>가 상황에 맞게 곱해집니다.
</td></tr>
<tr><td>

```xml
<colorChannel>skin</colorChannel>
```
</td><td>
<code>skin</code>
</td><td>
이 BodyAddon에 사용할 색상 채널을 설정합니다. 색상 채널에 대한 자세한 내용은 [[일반 설정|General-Settings]]을 참고하세요.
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
활성화되어 있고 이 BodyAddon에 variant 텍스처가 하나 이상 있으면, 실제로 사용할 variant는 <code>bodyaddons</code> 목록에서 바로 앞에 있는 BodyAddon과 같은 인덱스로 맞춰집니다. 귀나 뿔처럼 짝을 이루는 BodyAddon의 variant를 맞출 때 유용합니다.
</td></tr>
<tr><td>

```xml
<offsets>
  <south>
    <layerOffset>0.25</layerOffset>
    <offset>(0.42,-0.22)</offset>
    <bodyTypes>
      <Hulk>(0.48,-0.11)</Hulk>
      <Fat>(0.36,-0.18)</Fat>
    </bodyTypes>
    <headTypes>
      <Average_Normal>(0.40,-0.21)</Average_Normal>
    </headTypes>
    <portraitBodyTypes>
      <Hulk>(0.48,-0.11)</Hulk>
      <Fat>(0.36,-0.18)</Fat>
    </portraitBodyTypes>
    <portraitHeadTypes>
      <Average_Normal>(0.40,-0.21)</Average_Normal>
    </portraitHeadTypes>
  </south>
  <north>
    <!-- same structure repeated -->
  </north>
  <east>
    <!-- same structure repeated -->
  </east>
  <west>
    <!-- optional, mirrors east if omitted -->
  </west>
</offsets>
```
</td><td>
(설명 참조)
</td><td>
폰이 바라보는 방향에 따라 이 BodyAddon의 렌더 위치 오프셋을 설정합니다.<br/><br/>
각 방향 목록은 모두 선택 사항이며, 정의되지 않은 값에는 기본 <code>offset</code>가 사용됩니다. 이 기본값도 따로 없으면 `Vector2.zero (0,0)`입니다.<br/><br/>
<code>portraitBodyTypes</code>와 <code>portraitHeadTypes</code>도 선택 사항이며, 초상화에서 정렬이 어긋날 때만 사용하는 편이 좋습니다. 생략하면 일반 <code>bodyTypes</code>, <code>headTypes</code> 또는 그 기본값이 대신 사용됩니다.<br/><br/>
RimWorld 1.3 이하에서는 <code>headTypes</code>와 <code>portraitHeadTypes</code> 대신 <code>crownTypes</code>와 <code>portraitCrownTypes</code>를 사용했습니다.
</td></tr>
<tr><td>

```xml
<femaleOffsets>
  <!-- same options as above -->
</femaleOffsets>
```
</td><td>
(설명 참조)
</td><td>
(선택 사항) 종족의 여성 폰 전용 렌더 위치 오프셋을 설정합니다.
</td></tr>
<tr><td>

```xml
<shaderType>Transparent</shaderType>
```
</td><td>
<code>Cutout</code>
</td><td>
이 BodyAddon에 사용할 `ShaderType`를 설정합니다. 컬러 마스크를 사용하는 BodyAddon이라면 이 값은 <code>CutoutComplex</code>로 덮어씌워집니다.<br/><br/>
<strong>RimWorld v1.3 이상</strong>: pawn atlas(렌더 캐시) 때문에 기대한 것과 정확히 같지 않을 수 있습니다. 실제 월드에 그릴 셰이더가 아니라, atlas에 그릴 셰이더를 결정하기 때문입니다. 따라서 <code>TransparentPostLight</code> 같은 특수 셰이더를 기대하고 사용하는 경우 원하는 대로 동작하지 않을 수 있습니다.
</td></tr>
</tbody>
</table>

### 레거시 선택 설정

**RimWorld 1.4 이하** - 아래 설정은 RimWorld 1.5+에서는 더 이상 사용할 수 없습니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<bodyPart>CustomBodyPart</bodyPart>
```
or
```xml
<bodyPartLabel>left ear</bodyPartLabel>
```
</td><td>
(없음)
</td><td>
지정하면, 이 BodyAddon은 해당 신체 부위가 폰의 몸에 존재하고 빠지지 않았을 때만 표시됩니다. 보통 귀나 꼬리처럼 특정 신체 부위와 연동되는 애드온에 사용하며, 부위가 파괴되면 애드온도 함께 숨겨집니다. <code>bodyPart</code>는 `BodyPartDef`를 참조할 때 사용하고, <code>bodyPartLabel</code>은 `BodyDef` 안의 <code>label</code>을 참조할 때 사용합니다. 둘을 동시에 지정하면 두 조건을 모두 만족하는 부위가 존재하고 빠지지 않았을 때만 이 BodyAddon이 렌더링됩니다.
</td></tr>
<tr><td>

```xml
<drawWithoutPart>true</drawWithoutPart>
```
</td><td>
<code>false</code>
</td><td>
`true`로 설정하면, 빠진 신체 부위와 연결되어 있더라도 이 BodyAddon을 렌더링합니다. <code>MissingBodyPart</code> Hediff용 대체 텍스처를 보여주고 싶을 때 유용합니다. 자세한 내용은 [[확장 그래픽|Extension-Graphics]]을 참고하세요.
</td></tr>
<tr><td>

```xml
<geneRequirement>CustomGene</geneRequirement>
```
</td><td>
(없음)
</td><td>
<strong>Biotech DLC 전용</strong><br/><br/>
지정하면, 해당 `GeneDef`를 가진 종족 구성원에게만 이 BodyAddon이 표시됩니다.
</td></tr>
<tr><td>

```xml
<drawnOnGround>false</drawnOnGround>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 폰이 다운되었거나 큰 동물에게 넘어지는 등 엎드린 상태일 때 이 BodyAddon은 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<drawnInBed>false</drawnInBed>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 폰이 일반적으로 몸을 가리는 침대에 누워 있을 때 이 BodyAddon은 그려지지 않습니다. 보통 몸통이나 하반신 애드온에 사용합니다.<br/><br/>
수면용 바닥에는 적용되지 않습니다.
</td></tr>
<tr><td>

```xml
<drawnDesiccated>false</drawnDesiccated>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 폰의 시체가 말라붙은(골격만 남은) 상태일 때 이 BodyAddon은 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<drawForMale>false</drawForMale>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 이 BodyAddon은 남성 폰에게 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<drawForFemale>false</drawForFemale>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 이 BodyAddon은 여성 폰에게 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<drawDrafted>false</drawDrafted>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 이 BodyAddon은 드래프트된 폰에게 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<drawUndrafted>false</drawUndrafted>
```
</td><td>
<code>true</code>
</td><td>
비활성화하면, 이 BodyAddon은 드래프트되지 않은 폰에게 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<jobs>
  <drawNoJob>false</drawNoJob>
  <jobs>
    <li>
      <job>LayDown</job>
      <drawPostures>
        <li><key>LayingInBed</key><value>true</value></li>
      </drawPostures>
      <drawMoving>false</drawMoving>
      <drawUnmoving>true</drawUnmoving>
    </li>
    <li>
      <job>Arrest</job>
      <drawMoving>true</drawMoving>
      <drawUnmoving>false</drawUnmoving>
    </li>
  </jobs>
</jobs>
```
</td><td>
(없음)
</td><td>
종족 폰이 특정 작업을 수행할 때 이 BodyAddon을 그릴지 여부를 지정합니다.<br/><br/>
<code>drawNoJob</code>를 비활성화하면(기본값 <code>true</code>), 폰에게 현재 작업이 없을 때 이 BodyAddon은 그려지지 않습니다.<br/><br/>
<code>drawMoving</code>를 비활성화하면(기본값 <code>true</code>), 지정한 작업의 이동형 Toil을 수행 중일 때 이 BodyAddon은 그려지지 않습니다.<br/><br/>
<code>drawUnmoving</code>를 비활성화하면(기본값 <code>true</code>), 지정한 작업의 비이동 Toil을 수행 중일 때 이 BodyAddon은 그려지지 않습니다.
</td></tr>
<tr><td>

```xml
<hediffGraphics>
  <ProstheticBodyPart>
    Path/To/Texture
  </ProstheticBodyPart>
  <BionicBodyPart>
    Path/To/Texture
  </BionicBodyPart>
  <Frostbite>
    <path>Path/To/Base/Texture</path>
    <severity>
      <a0.8>Path/To/Extreme/Texture</a0.8>
      <a0.5>Path/To/Major/Texture</a0.5>
      <a0.2>Path/To/Minor/Texture</a0.2>
    </severity>
  </Frostbite>
</hediffGraphics>
```
</td><td>
(없음)
</td><td>
특정 Hediff가 있을 때 이 BodyAddon에 사용할 대체 텍스처를 지정할 수 있습니다. 보통 임플란트나 바이오닉용 대체 그래픽에 사용합니다.<br/><br/>
Hediff severity에 따라 다른 텍스처가 나오도록 목록을 둘 수도 있습니다.<br /><br/>
<strong>RimWorld 1.4 이상:</strong> 이 기능은 이제 [[확장 그래픽|Extension-Graphics]]으로 대체되었습니다.
</td></tr>
<tr><td>

```xml
<backstoryGraphics>
  <CustomBackstory>
    Path/To/Backstory/Texture
  </CustomBackstory>
  <AnotherCustomBackstory>
    Path/To/Backstory/Texture
  </AnotherCustomBackstory>
</backstoryGraphics>
```
</td><td>
(없음)
</td><td>
폰이 특정 뒷이야기를 가졌을 때 이 BodyAddon에 사용할 대체 텍스처를 지정할 수 있습니다.<br /><br/>
<strong>RimWorld 1.4 이상:</strong> 이 기능은 이제 [[확장 그래픽|Extension-Graphics]]으로 대체되었습니다.
</td></tr>
<tr><td>

```xml
<prioritization>
  <li>Hediff</li>
  <li>Backstory</li>
</prioritization>
```
</td><td>
<code>Backstory</code>
<code>Hediff</code>
</td><td>
기본적으로는 backstory override가 hediff 기반 override보다 우선합니다. 이 설정으로 우선순위를 바꿀 수 있습니다.<br /><br/>
<strong>RimWorld 1.4 이상:</strong> 이 기능은 이제 [[확장 그래픽|Extension-Graphics]]으로 대체되었습니다.
</td></tr>
<tr><td>

```xml
<backstoryRequirement>
  CustomBackstory
</backstoryRequirement>
```
</td><td>
(없음)
</td><td>
지정하면, 폰이 해당 뒷이야기를 가질 때만 이 BodyAddon이 그려집니다.
</td></tr>
<tr><td>

```xml
<hiddenUnderApparelTag>
  <li>CustomApparelTag</li>
</hiddenUnderApparelTag>
<hiddenUnderApparelFor>
<li>FullHead</li>
<li>UpperHead</li>
</hiddenUnderApparelFor>
```
</td><td>
(없음)
</td><td>
폰이 지정한 apparel 태그를 가진 의류를 입고 있거나, 지정한 `BodyPartGroup`을 덮는 의류를 입고 있으면 이 BodyAddon을 숨깁니다.
</td></tr>
</tbody>
</table>

## 확장 그래픽

RimWorld 1.4 이상에서는 BodyAddon에도 [[확장 그래픽|Extension-Graphics]]을 사용할 수 있습니다. 이는 <code>hediffGraphics</code> 시스템을 확장한 것입니다.
