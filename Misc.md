여기에는 인간형 외계 종족을 만들 때, 다소 특수한 상황에서 유용할 수 있는 추가 도구와 옵션들이 정리되어 있습니다.

## ```AlienRace.Info``` DefModExtension

Humanoid Alien Races는 `PawnKindDef`에 사용할 수 있는 커스텀 `DefModExtension`을 추가합니다.
이 확장은 [[일반 설정|General-Settings]]에서 제공되는 옵션 중 일부만 다루지만, 해당 설정이 이 특정 `PawnKind`에만 적용된다는 점이 다릅니다.

```xml
<PawnKindDef>
  <defName>MyRace_CustomPawnKind</defName>
  
  <!-- many fields omitted -->

  <modExtensions>
    <li Class="AlienRace.Info">
      <!-- mod extension settings go here -->
    </li>
  </modExtensions>
  
</PawnKindDef>
```

### 사용 가능한 설정
<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>

<tr><td>

```xml
<allowHumanBios>false</allowHumanBios>
```
</td><td>
(선택 사항, 기본값: <code>true</code>) 종족 수준에서 인간 `PawnBio` 사용이 허용되어 있을 때, 이 값을 <code>false</code>로 두면 이 `PawnKind`에 한해서 인간 `PawnBio` 사용을 비활성화합니다. 반대로 종족 자체가 인간 `PawnBio`를 허용하지 않는 경우, 여기서 <code>true</code>를 지정해도 아무 효과가 없습니다.
</td></tr>
<tr><td>

```xml
<maleGenderProbability>0.5</maleGenderProbability>
```
</td><td>
(선택 사항, 기본값: <code>0.5</code>) 이 `PawnKind`의 성별 확률을 덮어씁니다.

**주의**: 이 모드 확장을 사용하는 순간, 이 필드를 직접 채우지 않았더라도 기본값 <code>0.5</code>가 종족의 메인 설정을 덮어쓰게 됩니다.
</td></tr>

</tbody>
</table>


## 커스텀 생애 단계

Humanoid Alien Races에는 `LifeStageAges`용 커스텀 하위 클래스도 있으며, 이를 사용하면 특정 연령 구간에서 종족의 여러 설정을 덮어쓸 수 있습니다.

생애 단계 목록 항목에 `Class` 속성을 지정하면 사용할 수 있습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <defName>MyMod_MyRace</defName>
  
  <!-- many fields omitted -->
  
  <race>
    <lifeStageAges>
      <li Class="AlienRace.LifeStageAgeAlien">
        <def>MyRace_Larva</def>
        <minAge>0</minAge>
        
        <!-- settings go here -->
        
      </li>
      <li>
        <def>HumanlikeTeenager</def>
        <minAge>13</minAge>
      </li>
      <li>
        <def>HumanlikeAdult</def>
        <minAge>18</minAge>
      </li>
    </lifeStageAges>
  </race>
  
</AlienRace.ThingDef_AlienRace>
```

### 사용 가능한 설정
<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>

<tr><td>

```xml
<body>MyRace_LarvaBody</body>
```
</td><td>
(선택 사항) 지정하면 이 생애 단계에서 종족 구성원이 사용할 `BodyDef`를 덮어씁니다.
</td></tr>
<tr><td>

```xml
<headOffset />
<headOffsetSpecific />
<customDrawSize />
<customPortraitDrawSize />
<customHeadDrawSize />
<customPortraitHeadDrawSize />
<headFemaleOffset />
<headFemaleOffsetSpecific />
<customFemaleDrawSize />
<customFemalePortraitDrawSize />
<customFemaleHeadDrawSize />
<customFemalePortraitHeadDrawSize />
```
</td><td>
(선택 사항) 이 생애 단계에서 사용할 오프셋 값을 덮어씁니다. 자세한 내용은 [[일반 설정|General-Settings]]을 참고하세요.
</td></tr>

</tbody>
</table>

## 커스텀 BodyTypeDef

바닐라 `BodyType`가 종족에 맞지 않고, 커스텀 체형도 기존 바닐라 실루엣에 들어맞지 않는다면 직접 `BodyTypeDef`를 만들 수 있습니다. 참고용으로 바닐라 `BodyTypeDef`는 `Data/Core/Defs/Misc/BodyTypeDefs` 아래에서 확인할 수 있습니다.

다만 이렇게 하면 호환성 문제가 생길 수 있습니다. 커스텀 `BodyType`에 맞는 텍스처가 따로 없는 의류는 [[의류 그래픽|Apparel-Graphics]] fallback을 사용하지 않으면 오류 박스로 렌더링될 수 있습니다.

**(RimWorld 1.3 전용)**: 모든 `BodyTypeDef`에는 반드시 `woundAnchors`가 정의되어 있어야 합니다. 그렇지 않으면 종족 구성원이 다쳤을 때 침대에 누운 상태에서 신체 애드온과 머리카락이 제대로 렌더링되지 않을 수 있습니다.
