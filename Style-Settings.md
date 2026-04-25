StyleSettings는 종족의 머리 모양, 수염, 문신을 커스터마이즈하거나 비활성화하는 데 사용합니다. RimWorld 1.2 이하에서 쓰이던 <code>hairSettings</code>를 대체하는 방식입니다.

StyleSettings는 <code>alienRace</code> 안에 <code>styleSettings</code> 태그를 추가해 사용합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <styleSettings>
      <!-- Style settings are listed here -->
    </styleSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

StyleSettings에는 추상 클래스가 아닌 각 <code>StyleItemDef</code> 하위 클래스마다 항목을 둘 수 있습니다. 바닐라 RimWorld에서는 여기에 <code>HairDef</code>, <code>BeardDef</code>, <code>TattooDef</code>가 포함됩니다.

```xml
<styleSettings>
  <li>
    <key>HairDef</key>
    <value>
      <!-- options for HairDef usage -->
    </value>
  </li>
  <li>
    <key>BeardDef</key>
    <value>
      <!-- options for BeardDef usage -->
    </value>
  </li>
  <li>
    <key>TattooDef</key>
    <value>
      <!-- options for TattooDef usage -->
    </value>
  </li>
</styleSettings>
```

이 항목들은 모두 선택 사항이며, 생략한 Def는 인간과 마찬가지로 해당 스타일 아이템을 전부 사용할 수 있습니다.

## 설정

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<hasStyle>true</hasStyle>
```
</td><td>
<code>true</code>
</td><td>
`false`로 설정하면 해당 `StyleItemDef` 전체를 이 종족에서 비활성화합니다. 이것은 대머리 머리 모양이나 `NoBeard` 수염을 쓰는 것과는 <em>다릅니다</em>. 그 스타일 시스템 자체를 종족에서 제거하는 설정입니다.
</td></tr>
<tr><td>

```xml
<genderRespected>true</genderRespected>
```
</td><td>
<code>true</code>
</td><td>
<strong>RimWorld 1.4 and later only.</strong><br/><br/>

`false`로 설정하면 종족 구성원은 이 스타일 아이템의 성별 태그를 무시합니다.
</td></tr>
<tr><td>

```xml
<styleTags>
  <li>Urban</li>
  <li>Royal</li>
</styleTags>
```
</td><td>
(None)
</td><td>
지정하면 종족이 선호하는 스타일 변형을 해당 스타일 태그로 제한합니다. 이 태그는 `Core`의 <code>Defs/Misc/HairDefs/StyleItemCategoryDefs.xml</code>에 있는 <code>StyleItemCategoryDef</code> 항목과 연결됩니다.
</td></tr>
<tr><td>

```xml
<styleTagsOverride>
  <li>Urban</li>
  <li>Royal</li>
</styleTagsOverride>
```
</td><td>
(None)
</td><td>
지정하면 종족이 선호하는 스타일 변형을 해당 스타일 태그로 제한합니다.<br /><br />

이 override를 사용하면 파괴적 prefix 방식으로 적용되며, 바닐라의 <code>WantsToUseStyle</code> 코드는 실행되지 않습니다.
</td></tr>
<tr><td>

```xml
<bannedTags>
  <li>Punk</li>
</bannedTags>
```
</td><td>
(None)
</td><td>
<strong>RimWorld 1.4 and later only.</strong><br/><br/>

지정하면 종족에서 해당 스타일 태그를 사용할 수 없게 합니다.
</td></tr>
<tr><td>

```xml
<shader>Transparent</shader>
```
</td><td>
(Varies)
</td><td>
이 스타일 아이템을 그릴 때 사용할 셰이더 타입을 덮어씁니다. 머리카락과 수염의 기본 셰이더는 <code>Transparent</code>이고, 문신의 기본 셰이더는 <code>CutoutSkinOverlay</code>입니다.
</td></tr>

</tbody>
</table>
