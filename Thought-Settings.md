Thought Settings는 종족이 받는 `Thought`를 제한하거나 변경할 때 사용합니다. 주로 인간과 다르게 반응해야 하는 상황이나 사건에 대해, 해당 생각을 막거나 반대로 뒤집기 위해 사용됩니다.

Thought Settings는 `<code>ThingDef.ThingDef_AlienRace</code>`의 `<code>alienRace</code>` 태그 안에 정의해야 합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <thoughtSettings>
      <!-- Thought settings go here -->
    </thoughtSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

## 일반 설정

별도 언급이 없다면 아래 설정은 모두 선택 사항입니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<replacerList>
  <li>
    <original>AttendedParty</original>
    <replacer>AlienAttendedParty</replacer> 
  </li>
  <li>
    <original>AteWithoutTable</original>
    <replacer>AlienHatesTables</replacer> 
  </li>
</replacerList>
```
</td><td>
종족에 적용될 때 특정 <code>ThoughtDef</code>를 다른 생각으로 바꿉니다.<br/><br/>
덮어쓰고 싶은 `ThoughtDef`마다 별도의 목록 항목(`<code>li</code>`)을 사용해야 합니다.
</td></tr>
<tr><td>

```xml
<cannotReceiveThoughts>
  <li>SleptOnGround</li>
  <li>SoakingWet</li>
</cannotReceiveThoughts>
```
</td><td>
특정 <code>ThoughtDef</code>를 종족이 전혀 받지 못하게 만듭니다.<br/><br/>
막고 싶은 `ThoughtDef`마다 별도의 목록 항목(`<code>li</code>`)을 사용해야 합니다.
</td></tr>
<tr><td>

```xml
<restrictedThoughts>
  <li>AlienPain</li>
  <li>AlienEnvironmentThought</li>
</restrictedThoughts>
```
</td><td>
해당 생각이 오직 종족에게만 적용되도록 지정합니다.<br/><br/>
제한하고 싶은 `ThoughtDef`마다 별도의 목록 항목(`<code>li</code>`)을 사용해야 합니다.
</td></tr>
<tr><td>

```xml
<canStillReceiveThoughts>
  <li>Pain</li>
  <li>AteWithoutTable</li>
</canStillReceiveThoughts>
```
</td><td>
제한 여부와 상관없이 종족이 계속 사용할 수 있는 생각을 지정합니다.<br/><br/>
허용 목록에 넣고 싶은 `ThoughtDef`마다 별도의 목록 항목(`<code>li</code>`)을 사용해야 합니다.
</td></tr>
<tr><td>

```xml
<cannotReceiveThoughtsAtAll>true</cannotReceiveThoughtsAtAll>
```
</td><td>
<code>canStillReceiveThoughts</code>에 화이트리스트로 지정된 것들을 제외하면, 종족이 어떤 생각도 받지 않게 합니다.
</td></tr>
</tbody>
</table>


## 특수 설정

아래 설정은 표에 적힌 값이 기본값이며, 기본 동작을 바꾸고 싶을 때만 추가하면 됩니다. 참고로 RimWorld에서 "humanlike"는 `Humanlike` 지능을 지닌 모든 종족을 뜻하며, 여기에는 인간뿐 아니라 Humanoid Alien Races로 만든 대부분의 종족도 포함됩니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<ateThoughtGeneral>
  <thought>AteHumanlikeMeatDirect</thought>
  <ingredientThought>AteHumanlikeMeatAsIngredient</ingredientThought>
</ateThoughtGeneral>
```
</td><td>
종족이 인간형 고기를 먹었을 때 받는 생각을 결정합니다. 고기를 직접 먹었는지, 아니면 식사의 재료로 들어간 것을 먹었는지에 따라 생각을 따로 지정합니다.
</td></tr>
<tr><td>

```xml
<butcherThoughtGeneral>
  <thought>ButcheredHumanlikeCorpse</thought>
  <knowThought>KnowButcheredHumanlikeCorpse</knowThought>
</butcherThoughtGeneral>
```
</td><td>
종족이 인간형 종족의 시체를 도축했을 때 받는 생각을 결정합니다.
`knowThought`는 직접 도축에 참여하지 않았지만, 그 사실을 아는 같은 식민지 구성원이 받는 생각입니다.
</td></tr>
<tr><td>

```xml
<butcherThoughtSpecific>
  <li>
    <raceList>
      <li>Human</li>
    </raceList>
    <thought>ButcheredHuman</thought>
    <knowThought>KnowButcheredHuman</knowThought>
  </li>
</butcherThoughtSpecific>
<ateThoughtSpecific>
  <li>
    <raceList>
      <li>Human</li>
    </raceList>
    <thought>AteHumanlikeMeatDirect</thought>
    <ingredientThought>AteHumanIngredient</ingredientThought>
  </li>
</ateThoughtSpecific>
```
</td><td>
특정 종족을 도축하거나 먹을 때만 다른 생각을 적용하고 싶다면, 이런 식으로 종족별 태그를 사용할 수 있습니다. 예를 들어 자기 종족을 먹는 것만 꺼리고, 다른 인간형 종족을 먹는 것은 별로 신경 쓰지 않는 종족을 만들 때 자주 쓰입니다.
</td></tr>
</tbody>
</table>
