RaceSettings는 다양한 추가 호환성 기능을 켜기 위해 사용하는 옵션입니다.

RaceSettings는 커스텀 Def 타입이며, 아래 설정은 모두 `AlienRace.RaceSettings` Def 객체 안에 들어가야 합니다.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  
  <AlienRace.RaceSettings>
    <defName>MyRace_RaceSettings</defName>
    
    <!-- options placed here -->
    
  </AlienRace.RaceSettings>

</Defs>
```

다른 모든 Def와 마찬가지로 `defName`은 모든 모드 전체에서 고유해야 합니다. 따라서 모드 충돌을 방지하기 위해 고유한 접두사를 쓰는 것을 강력히 권장합니다.

## PawnKind 설정

아래 설정은 모두 RaceSettings Def 내부의 `pawnKindSettings` 태그 안에 들어가야 합니다.

```xml
<AlienRace.RaceSettings>
  <defName>MyRace_RaceSettings</defName>

  <pawnKindSettings>
    <!-- options placed here -->
  </pawnKindSettings>

</AlienRace.RaceSettings>
```

<table>
<thead>
<tr><th align="left">설정</th><th align="left">기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>

<tr><td>

```xml
<startingColonists>
  <li>
    <pawnKindEntries>
      <li>
        <kindDefs>
          <li>MyRace_ColonistPawnKind</li>
        </kindDefs>
        <chance>100.0</chance>
      </li>
    </pawnKindEntries>
    <factionDefs>
      <li>PlayerColony</li> 
    </factionDefs>
  </li>
</startingColonists>
```
</td><td>
(선택 사항) 지정한 플레이어 `FactionDef`의 시작 멤버로 종족이 무작위 생성될 수 있게 합니다. 주로 바닐라 시나리오나 다른 모드의 시나리오에 종족을 추가할 때 사용합니다. 종족이 NPC 세력이나 자체 커스텀 시작 시나리오에서만 등장하면 된다면 필요하지 않습니다.

`chance`는 가중치 값이며, 해당 `FactionDef`의 기본값은 <code>100</code>입니다.

`PlayerColony`는 `Crashlanded`, `Rich Explorer`, `Naked Brutality`에 사용되는 바닐라 `FactionDef`입니다. `Lost Tribe`는 `PlayerTribe`를 사용합니다.
</td></tr>
<tr><td>

```xml
<alienwandererkinds>
  <li>
    <pawnKindEntries>
      <li>
        <kindDefs>
          <li>ExampleAlienKind</li>
        </kindDefs>
        <chance>100.0</chance>
      </li>
    </pawnKindEntries>
    <factionDefs>
      <li>PlayerColony</li> 
    </factionDefs>
  </li>
</alienwandererkinds>
```
</td><td>
(선택 사항) 지정한 플레이어 `FactionDef`에서 발생하는 Wanderer Joins 이벤트에 종족이 무작위 생성될 수 있게 합니다.

형식은 위의 <code>startingColonists</code>와 같습니다.
</td></tr>
<tr><td>

```xml
<alienslavekinds>
  <li>
    <kindDefs>
      <li>MyRace_SlavePawnKind</li>
    </kindDefs>
    <chance>100.0</chance>
  </li>
</alienslavekinds>
```
</td><td>
(선택 사항) 종족이 NPC 세력의 캐러밴과 정착지에서 노예로 생성될 수 있게 합니다.

`chance`는 가중치 값이며, 바닐라 인간 노예의 값이 <code>100</code>입니다. 따라서 여기서 <code>chance</code>를 <code>100</code>으로 두면 지정한 `PawnKind`가 바닐라 인간 노예와 같은 빈도로 등장합니다.
</td></tr>
<tr><td>

```xml
<alienrefugeekinds>
  <li>
    <kindDefs>
      <li>MyRace_RefugeePawnKind</li>
    </kindDefs>
    <chance>100.0</chance>
  </li>
</alienrefugeekinds>
```
</td><td>
(선택 사항) Space Refugee Pods 같은 퀘스트 이벤트에서 종족이 난민으로 생성될 수 있게 합니다.

`chance`는 가중치 값이며, 바닐라 인간 난민의 값이 <code>100</code>입니다. 따라서 여기서 <code>chance</code>를 <code>100</code>으로 두면 지정한 `PawnKind`가 바닐라 인간 난민과 같은 빈도로 등장합니다.
</td></tr>

</tbody>
</table>

## 공용 BodyAddons

RaceSettings를 사용하면 모든 인간형 종족에 붙는 BodyAddon을 만들 수 있습니다.

```xml
<AlienRace.RaceSettings>
  <defName>MyRace_RaceSettings</defName>

  <universalBodyAddons>
    <!-- options placed here -->
  </universalBodyAddons>

</AlienRace.RaceSettings>
```

이 기능은 Extension Graphics를 통해 여러 종족 사이에서 BodyAddon을 공유할 때 유용하며, 그 외 동작 방식은 일반 BodyAddon과 동일합니다.

자세한 내용은 [[신체 애드온|Body-Addons]] 문서를 참고하세요.

## 뒷이야기 태그 삽입

**(RimWorld v1.3 이하 전용)**: 이 기능은 바닐라 게임이 뒷이야기를 `BackstoryDef`로 옮기면서 사실상 폐기되었고, RimWorld 1.4에서는 더 이상 사용 가능하지도 필요하지도 않습니다.
외부 뒷이야기에 커스텀 `spawnCategories`를 추가하고 싶다면 일반적인 [PatchOperation](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations)을 사용하면 됩니다.

```xml
<AlienRace.RaceSettings>
  <defName>MyRace_RaceSettings</defName>
  
  <backstoryTagInsertion>
    <li>
      <backstories>
        <li>SpecificBackstoryName</li>
        <li>AnotherBackstoryName</li>
      </backstories>
      <spawnCategories>
        <li>MyRace_CustomSpawnCategory</li>
      </spawnCategories>
    </li>
  </backstoryTagInsertion>
  
</AlienRace.RaceSettings>
```
