*(이 문서는 [[그래픽 경로|Graphic-Paths]]의 하위 페이지입니다.)*

**이 기능은 RimWorld 1.4용 Humanoid Alien Races에서만 사용할 수 있습니다.** 이전 버전에서는 지원되지 않습니다.

Apparel Graphics를 사용하면 종족이 착용하는 의류의 override 및 fallback 그래픽을 지정할 수 있습니다.
다음과 같은 방식으로 의류 호환성을 개선할 때 유용합니다.

1. 비표준 머리 형태를 가진 종족을 위해 전용 모자 텍스처를 제공할 때
2. 바닐라 체형용 텍스처를 덮어쓰는 종족에 대체 텍스처를 제공할 때
3. 커스텀 체형 종족이 전용 텍스처가 없는 의류를 입을 경우를 대비해 fallback 텍스처를 제공할 때

Apparel Graphics는 [[그래픽 경로|Graphic-Paths]] 안에서 다음과 같이 지정할 수 있습니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <graphicPaths>
      <apparel>
        <!-- Apparel Graphics options go here -->
      </apparel>
    </graphicPaths>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

# 설정

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<individualPaths>
  <li>
    <key>Apparel_CowboyHat</key>
    <value>Path/To/Hat/Texture</value>
  </li>
  <li>
    <key>Apparel_Parka</key>
    <value>Path/To/Parka/Texture</value>
  </li>
  <li>
    <key>CustomApparelDef</key>
    <value>Path/To/Custom/Texture</value>
  </li>
</individualPaths>
```
</td><td>
지정하면 해당 의류의 <code>wornGraphicPath</code>를 종족 전용으로 덮어씁니다.
이 경로들에는 <code>pathPrefix</code>가 적용되지 않습니다.
</td></tr>
<tr><td>

```xml
<pathPrefix>Path/Prefix/</pathPrefix>
```
</td><td>
지정하면 종족이 착용하는 모든 의류(머리 장비 포함)의 <code>wornGraphicPath</code> 앞에 이 접두사를 붙여 커스텀 텍스처를 찾습니다.
</td></tr>
<tr><td>

```xml
<fallbacks>
  <li>
    <!-- fallback options go here -->
  </li>
  <li>
    <!-- more options go here -->
  </li>
  <li>
    <!-- you can do this all day -->
  </li>
</fallbacks>
```
</td><td>
여러 조건에 따라 fallback 텍스처를 지정합니다. fallback은 목록 순서대로 검사되며, 각 의류마다 가장 먼저 조건이 맞는 항목이 사용됩니다. 자세한 내용은 아래 Fallback Options 섹션을 참고하세요.
</td></tr>
<tr><td>

```xml
<overrides>
  <li>
    <!-- override options go here -->
  </li>
  <li>
    <!-- more options go here -->
  </li>
  <li>
    <!-- you can do this all day -->
  </li>
</overrides>
```
</td><td>
여러 조건에 따라 override 텍스처를 지정합니다. 옵션과 로직은 위의 fallback과 같지만, 원본 텍스처보다 먼저 검사됩니다.
</td></tr>
<tr><td>

```xml
<bodyTypeFallback>Hulk</bodyTypeFallback>
```
</td><td>
기본값: (없음)<br /><br />

지정하면 다른 override 옵션에서 사용할 수 있는 텍스처를 찾지 못했을 때, 해당 체형의 텍스처를 fallback으로 사용하려고 시도합니다.
</td></tr>
<tr><td>

```xml
<femaleBodyTypeFallback>Thin</femaleBodyTypeFallback>
```
</td><td>
기본값: (없음)<br /><br />

지정하면 다른 override 옵션에서 사용할 수 있는 텍스처를 찾지 못했을 때, 종족의 여성 폰에 한해 해당 체형의 텍스처를 fallback으로 사용하려고 시도합니다.
</td></tr>
</tbody>
</table>

## Fallback 옵션

다음 옵션은 `<fallbacks>` 항목 안에서 사용할 수 있습니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<wornGraphicPath>Path/To/Texture</wornGraphicPath>
```
or
```xml
<wornGraphicPaths>
  <li>Path/To/Texture</li>
  <li>Path/To/Another/Texture</li>
  <li>Path/To/Alternate/Texture</li>
</wornGraphicPaths>
```
</td><td>
이 fallback이 해당 의류에 적합할 때 사용할 텍스처입니다.<br/><br/>
복수형인 <code>wornGraphicPaths</code>를 쓰면 의류 Def의 <code>HashCode</code>를 기준으로 목록에서 반랜덤하게 하나가 선택됩니다.<br/><br/>
<em>팁: 완전히 투명한 텍스처를 사용해 의류를 보이지 않게 만드는 것도 가능합니다.</em>
</td></tr>
<tr><td>

```xml
<apparelTags>
  <li>IndustrialBasic</li>
  <li>MyApparelTag</li>
</apparelTags>
```
</td><td>
지정하면 의류가 해당 apparel 태그 중 하나 이상을 가지고 있을 때만 이 fallback이 사용됩니다.
</td></tr>
<tr><td>

```xml
<bodyPartGroups>
  <li>Torso</li>
  <li>Legs</li>
</bodyPartGroups>
```
</td><td>
지정하면 의류가 지정한 신체 부위 그룹 중 하나 이상을 덮고 있을 때만 이 fallback이 사용됩니다.
</td></tr>
<tr><td>

```xml
<layers>
  <li>Overhead</li>
  <li>Shell</li>
  <li>Middle</li>
  <li>OnSkin</li>
</layers>
```
</td><td>
지정하면 의류가 지정한 apparel 레이어 중 하나 이상을 차지할 때만 이 fallback이 사용됩니다.
</td></tr>
</tbody>
</table>

모든 경로 노드는 [[확장 그래픽|Extension-Graphics]]도 지원합니다. 예를 들어 폰의 성별에 따라 다른 `<pathPrefix>` 값을 지정할 수 있습니다.

```xml
<graphicPaths>
  <apparel>

    <pathPrefix>
      <path>MyRace/</path>
      <extendedGraphics>
        <Gender For="Male">MyRace/Male/</Gender>
        <Gender For="Female">MyRace/Female/</Gender>
      </extendedGraphics>
    </pathPrefix>

  </apparel>
</graphicPaths>
```

`<individualPaths>`나 `<fallbacks>`에서 Extension Graphics를 사용할 경우, 폰의 `BodyType`은 경로 끝에 자동으로 붙지 않습니다. 필요하다면 직접 명시해야 합니다.

```xml
<graphicPaths>
  <apparel>

    <fallback>
      <li>
        <extendedGraphics>
          <Gender For="Male">MyRace/Apparel/CustomOutfit_Male</Gender>
          <Gender For="Female">MyRace/Apparel/CustomOutfit_Female</Gender>
        </extendedGraphics>
      </li>
    </pathPrefix>

  </apparel>
</graphicPaths>
```

## Override 우선순위

Apparel Graphics는 다음 순서로 처리됩니다.

1. 특정 의류 타입에 대한 `individualPaths`가 지정되어 있으면 그 경로를 사용합니다. 이 경로에서 사용할 수 있는 텍스처를 찾지 못하더라도 추가 fallback은 사용되지 않습니다.
2. `prefixPath`가 설정되어 있으면, 종족 전용 커스텀 텍스처를 먼저 찾습니다. 텍스처를 찾지 못하면 다음 단계로 넘어갑니다.
3. 표준 `wornGraphicPath`에서 사용할 수 있는 텍스처를 찾습니다. 찾지 못하면 fallback 옵션을 검사합니다.
4. 개별 `fallbacks` 항목을 의류와 대조합니다. 조건이 맞으면 지정한 그래픽 경로를 대신 사용합니다. 여기서도 사용할 수 있는 텍스처를 찾지 못하면 이후 fallback은 더 이상 시도하지 않습니다.
5. 폰이 여성이고 `femaleBodyTypeFallback`이 설정되어 있으면, 해당 체형 텍스처를 사용하려고 시도합니다. 실패하면 다음 단계로 넘어갑니다.
6. `bodyTypeFallback`이 설정되어 있으면, 해당 체형 텍스처를 사용하려고 시도합니다.
7. 그래도 모두 실패하면 바닐라 동작처럼 표준 `wornGraphicPath`를 사용합니다. 여기까지 왔다면 오류가 발생할 가능성이 높습니다.

# 예시

## 예시 1: 커스텀 BodyType Fallback

종족이 완전히 커스텀 `BodyType`를 사용하는 경우, 지원되지 않는 의류에는 그 체형용 텍스처가 없어서 문제가 생기기 쉽습니다. 예전에는 지원 의류만 화이트리스트로 허용하는 식으로 처리하는 경우가 많았지만, 이제는 `<fallbacks>`를 사용해 지원되지 않는 의류를 입었을 때 대신 쓸 텍스처를 지정할 수 있습니다.

```xml
<graphicPaths>
  <apparel>

    <fallbacks>
      <!-- Override all industrial military headwear with a helmet texture -->
      <li>
        <wornGraphicPath>MyRace/Things/Apparel/CustomHelmet</wornGraphicPath>
        <layers>
          <li>Overhead</li>
        </layers>
        <apparelTags>
          <li>IndustrialMilitaryBasic</li>
          <li>IndustrialMilitaryAdvanced</li>
        </apparelTags>
      </li>
      <!-- Override all industrial military chest armor with an armor texture -->
      <li>
        <wornGraphicPath>MyRace/Things/Apparel/CustomArmor</wornGraphicPath>
        <bodyPartGroups>
          <li>Torso</li>
        </bodyPartGroups>
        <apparelTags>
          <li>IndustrialMilitaryBasic</li>
          <li>IndustrialMilitaryAdvanced</li>
        </apparelTags>
      </li>
      <!-- Override all other chest apparel with a shirt texture -->
      <li>
        <wornGraphicPath>MyRace/Things/Apparel/CustomShirt</wornGraphicPath>
        <bodyPartGroups>
          <li>Torso</li>
        </bodyPartGroups>
      </li>
      <!-- Make all remaining non-supported apparel invisible -->
      <li>
        <wornGraphicPath>MyRace/Things/Apparel/TransparenTexture</wornGraphicPath>
      </li>
    </fallbacks>

  </apparel>
</graphicPaths>
```

반대로 종족의 커스텀 체형이 어떤 바닐라 체형과 충분히 비슷해서, 그 체형 텍스처를 대신 써도 괜찮다면 아래처럼 fallback을 둘 수도 있습니다.

```xml
<graphicPaths>
  <apparel>

    <!-- Use Hulk textures for male and non-gendered pawns -->
    <bodyTypeFallback>Hulk</bodyTypeFallback>

    <!-- Use Thin textures for female pawns -->
    <femaleBodyTypeFallback>Thin</femaleBodyTypeFallback>

  </apparel>
</graphicPaths>
```

## 예시 2: 종족 전용 Override

다음과 같은 경우에는 종족 전용 override 텍스처를 사용하는 편이 좋습니다.

1. 바닐라 체형용 커스텀 텍스처가 있는 경우 (예: `Female`를 덮어쓰는 Kurin 체형)
2. 일반 인간용 모자가 잘 맞지 않는 커스텀 머리 텍스처를 쓰는 경우
3. 그냥 종족이 입는 일반 의류의 외형을 다르게 보이게 하고 싶은 경우

가장 권장되는 방법은 Path Prefix를 사용하는 것입니다.

```xml
<graphicPaths>
  <apparel>

    <!-- Prefix is added to all apparel texture requests for this race -->
    <pathPrefix>MyRace/</pathPrefix>

  </apparel>
</graphicPaths>
```

예를 들어, 바닐라 카우보이 모자와 더스터의 `wornGraphicPath`는 다음과 같습니다.

```
Things/Pawn/Humanlike/Apparel/CowboyHat/CowboyHat
Things/Pawn/Humanlike/Apparel/Duster/Duster
```

접두사가 활성화되면, Apparel Graphics는 대신 아래 경로에서 텍스처를 찾으려고 시도합니다.

```
MyRace/Things/Pawn/Humanlike/Apparel/CowboyHat/CowboyHat
MyRace/Things/Pawn/Humanlike/Apparel/Duster/Duster
```

또는 특정 의류 Def만 골라서 override할 수도 있습니다.

```xml
<graphicPaths>
  <apparel>

    <individualPaths>
      <li>
        <key>Apparel_Tuque</key>
        <value>MyCustomRace/Apparel/Headwear/AlienTuque</value>
      </li>
      <li>
        <key>Apparel_Parka</key>
        <value>MyCustomRace/Apparel/Body/AlienParka</value>
      </li>
    </individualPaths>

  </apparel>
</graphicPaths>
```
