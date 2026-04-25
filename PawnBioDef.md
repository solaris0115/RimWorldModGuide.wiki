PawnBioDef는 바닐라 RimWorld의 "backer pawn"처럼, 종족을 위한 특정 고정 캐릭터를 만들 때 사용합니다.

개별 캐릭터는 <code>AlienRace.PawnBioDef</code> Def로 정의합니다.

```xml
<AlienRace.PawnBioDef>
  <!-- pawn bio fields go here -->
</AlienRace.PawnBioDef>
```

## PawnBioDef 필드

<table>
<thead>
<tr><th align="left">필드</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<defName>MyRace_MyPawnBio</defName>
```
</td>
<td>
(필수) 다른 모든 Def와 마찬가지로 <code>defName</code>은 반드시 필요하며, 모든 모드 전체에서 고유해야 합니다. 다만 PawnBioDef에서는 코드에서 따로 저장하거나 참조하는 값이 아니므로, 이름 자체는 임의로 정해도 됩니다.
</td></tr>
<tr><td>

```xml
<childhood>MyRace_SpecificChildBackstory</childhood>
<adulthood>MyRace_SpecificAdultBackstory</adulthood>
```
</td>
<td>
(필수) 이 캐릭터에 사용할 뒷이야기를 지정합니다.
</td></tr>
<tr><td>

```xml
<gender>Male</gender>
```
</td>
<td>
(선택 사항, 기본값: <code>Either</code>) 이 캐릭터의 성별을 지정합니다.
사용 가능한 값은 <code>Either</code> (기본값), <code>Male</code>, <code>Female</code>입니다.
</td></tr>
<tr><td>

```xml
<name>
  <first>John</first>
  <nick>Boogeyman</nick>
  <last>Wick</last>
</name>
```
</td>
<td>
(필수) 이 캐릭터의 이름을 설정합니다.
</td></tr>
<tr><td>

```xml
<validRaces>
  <li>Human</li>
  <li>MyRaceDefName</li>
</validRaces>
```
</td>
<td>
(필수) 이 캐릭터가 어떤 종족으로 생성될 수 있는지 지정합니다.
</td></tr>
<tr><td>

```xml
<factionLeader>true</factionLeader>
```
</td>
<td>
(선택 사항) <code>true</code>로 설정하면 이 캐릭터는 세력 지도자로만 생성될 수 있으며, 세력 지도자 후보로도 더 높은 우선순위를 가집니다.
</td></tr>
<tr><td>

```xml
<forcedHediffs>
  <li>Malnutrition</li>
</forcedHediffs>
```
</td>
<td>
(선택 사항) 이 캐릭터가 생성 시 함께 가질 `HediffDef`를 지정합니다.
</td></tr>
<tr><td>

```xml
<forcedItems>
  <Gun_Autopistol>1</Gun_Autopistol>
</forcedItems>
```
</td>
<td>
(선택 사항) 생성될 때 이 캐릭터의 인벤토리에 아이템을 추가합니다.
뒷이야기의 <code>forcedItems</code>와 비슷하게 소지품 제한을 무시하며, 땅에 떨어뜨리지 않고 폰의 인벤토리에 직접 들어갑니다.
</td></tr>
</tbody>
</table>

## 전체 예시

```xml
<AlienRace.PawnBioDef>
  <defName>MyRace_NanomachinesSon</defName>
  <childhood>MyRace_FootballPlayer</childhood>
  <adulthood>MyRace_StateSenator</adulthood>
  <gender>Male</gender>
  <name>
    <first>Steven</first>
    <nick>Senator</nick>
    <last>Armstrong</last>
  </name>
  <validRaces>
    <li>MyRaceDefName</li>
  </validRaces>
  <factionLeader>true</factionLeader>
  <forcedHediffs>
    <li>LuciferiumHigh</li>
  </forcedHediffs>
</AlienRace.PawnBioDef>
```

```xml
<AlienRace.PawnBioDef>
  <defName>Custom_BabaYaga</defName>
  <childhood>Custom_OrphanRecruit</childhood>
  <adulthood>Custom_LegendaryHitman</adulthood>
  <gender>Male</gender>
  <name>
    <first>John</first>
    <nick>Boogeyman</nick>
    <last>Wick</last>
  </name>
  <validRaces>
    <li>Human</li>
  </validRaces>
  <forcedItems>
    <Gun_Autopistol>1</Gun_Autopistol>
  </forcedItems>
</AlienRace.PawnBioDef>
```
