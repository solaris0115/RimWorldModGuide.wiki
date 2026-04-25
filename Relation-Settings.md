Relation Settings는 종족 구성원 사이에 생성되는 특정 `PawnRelation`의 이름이나 생성 확률을 조정할 때 사용합니다.

Relation Settings는 `<code>ThingDef.ThingDef_AlienRace</code>`의 `<code>alienRace</code>` 태그 안에 정의해야 합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <relationSettings>
      <!-- Relation settings go here -->
    </relationSettings>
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
<relationChanceModifierLover>1</relationChanceModifierLover>
<relationChanceModifierExLover>1</relationChanceModifierExLover>

<relationChanceModifierFiance>1</relationChanceModifierFiance>
<relationChanceModifierSpouse>1</relationChanceModifierSpouse>
<relationChanceModifierExSpouse>1</relationChanceModifierExSpouse>

<relationChanceModifierParent>1</relationChanceModifierParent>
<relationChanceModifierChild>1</relationChanceModifierChild>
<relationChanceModifierSibling>1</relationChanceModifierSibling>
```
</td><td>
이 값들은 무작위 관계 생성에 사용되는 기본적인 8개의 `PawnRelationDef`를 대상으로 합니다.
모든 값의 기본값은 `1`이며, 여기서 지정한 값은 각 `PawnRelationDef`의 기본 <code>generationChanceFactor</code>에 곱해집니다. 예를 들어 `2.0`을 쓰면 인간보다 해당 관계가 두 배 자주 생성되고, `0`을 쓰면 무작위 생성에서 완전히 제외됩니다.
</td></tr>
<tr><td>

```xml
<renamer>
   <li>
      <relation>Parent</relation>
      <label>Patron</label>
      <femaleLabel>Matron</femaleLabel>
   </li>
</renamer>
```
</td><td>
이 설정을 사용하면 종족 구성원에게 표시될 때 바닐라 관계 명칭을 다른 이름으로 바꿀 수 있습니다.
</td></tr>
</tbody>
</table>
