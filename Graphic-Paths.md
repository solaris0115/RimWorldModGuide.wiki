Graphic Paths는 종족과 관련된 여러 텍스처 경로를 덮어쓸 때 사용합니다.
**이 섹션은 RimWorld v1.4에서 크게 바뀌었다는 점에 유의하세요.**

Graphic Paths는 <code>alienRace</code> 태그 안에 넣어야 합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <graphicPaths>
      <!-- Graphic Paths are listed here -->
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
<body>Alternate/Path/Prefix/</body>
```
or
```xml
<body>
  <path>Alternate/Path/Prefix/</path>
  <!-- Extension Graphics here -->
</body>
```
</td><td>
기본값: <code>Things/Pawn/Humanlike/Bodies/</code><br /><br />

`BodyTypeDef`에 정의된 파일명 앞부분 경로를 교체하는 방식으로 몸체 텍스처 경로를 덮어씁니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<bodyMasks>Path/To/Textures</bodyMasks>
```
or
```xml
<bodyMasks>
  <path>Path/To/Textures</path>
  <!-- Extension Graphics here -->
</bodyMasks>
```
</td><td>
기본값: (없음)<br /><br />

지정하면 해당 위치의 텍스처를 몸체 텍스처용 컬러 마스크로 적용합니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<head>Alternate/Path/Prefix/</head>
```
or
```xml
<head>
  <path>Alternate/Path/Prefix/</path>
  <!-- Extension Graphics here -->
</head>
```
</td><td>
기본값: <code>Things/Pawn/Humanlike/Heads/</code><br /><br />

`HeadTypeDef`에 정의된 파일명 앞부분 경로를 교체하는 방식으로 머리 텍스처 경로를 덮어씁니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<headMasks>Path/To/Textures</headMasks>
```
or
```xml
<headMasks>
  <path>Path/To/Textures</path>
  <!-- Extension Graphics here -->
</headMasks>
```
</td><td>
기본값: (없음)<br /><br />

지정하면 해당 위치의 텍스처를 머리 텍스처용 컬러 마스크로 적용합니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<skeleton>Alternate/Path</skeleton>
```
or
```xml
<skeleton>
  <path>Alternate/Path</path>
  <!-- Extension Graphics here -->
</skeleton>
```
</td><td>
기본값: <code>Things/Pawn/Humanlike/HumanoidDessicated</code><br /><br />

인간 시체가 말라붙었을 때 사용하는 `Dessicated`, 즉 "해골" 텍스처를 덮어씁니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<skull>Alternate/Path</skull>
```
or
```xml
<skull>
  <path>Alternate/Path</path>
  <!-- Extension Graphics here -->
</skull>
```
</td><td>
기본값: <code>Things/Pawn/Humanlike/Heads/None_Average_Skull</code><br /><br />

말라붙은 인간 시체에 사용되는 두개골 텍스처를 덮어씁니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<stump>Alternate/Path</stump>
```
or
```xml
<stump>
  <path>Alternate/Path</path>
  <!-- Extension Graphics here -->
</stump>
```
</td><td>
기본값: <code>Things/Pawn/Humanlike/Heads/None_Average_Stump</code><br /><br />

목이 잘린 인간 시체에 사용되는 절단면 텍스처를 덮어씁니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<swaddle>Alternate/Path</swaddle>
```
or
```xml
<swaddle>
  <path>Alternate/Path</path>
  <!-- Extension Graphics here -->
</swaddle>
```
</td><td>
기본값: <code>Things/Pawn/Humanlike/Apparel/SwaddledBaby/Swaddled_Child</code><br /><br />

아기에게 사용되는 포대기 텍스처를 덮어씁니다.
[[확장 그래픽|Extension-Graphics]]을 지원합니다.
</td></tr>
<tr><td>

```xml
<apparel>
  <!-- Apparel override settings here -->
</apparel>
```
</td><td>
기본값: (없음)<br /><br />

의류 텍스처의 override와 fallback을 설정합니다. 자세한 내용은 [[의류 그래픽|Apparel-Graphics]]을 참고하세요.
</td></tr>
<tr><td>

```xml
<skinShader>CutoutSkin</skinShader>
```
</td><td>
기본값: <code>CutoutSkin</code><br /><br />

종족 폰을 렌더링할 때 사용하는 기본 <code>ShaderType</code>를 덮어씁니다. 기본값인 <code>CutoutSkin</code>은 그림자에 붉은 기를 더하는데, 이게 어색하게 보인다면 <code>Cutout</code>으로 바꾸거나 아래의 <code>skinColor</code>를 조정할 수 있습니다.
</td></tr>
<tr><td>

```xml
<skinColor>(1,0,0,1)</skinColor>
```
</td><td>
기본값: <code>(1,0,0,1)</code><br /><br />

<code>CutoutSkin</code>이 종족 폰에 사용할 기본 색상을 덮어씁니다.
</td></tr>
</tbody>
</table>

## RimWorld v1.4

RimWorld v1.4부터는 생애 단계별 override를 목록 항목이 아니라 [[확장 그래픽|Extension-Graphics]]으로 처리하게 되었기 때문에, `GraphicPaths`는 더 이상 리스트가 아닙니다. 예전에는 단순 경로만 받던 모든 필드에서 이제 Extension Graphics를 사용할 수 있습니다.
