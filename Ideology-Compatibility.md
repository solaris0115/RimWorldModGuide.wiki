다음은 [Ideology DLC](https://store.steampowered.com/app/1392840/RimWorld__Ideology/)와의 호환성을 위한 옵션과 기능입니다.

## 종족

종족 수준에서 Ideology를 위한 특별한 호환성 설정은 필요하지 않습니다.

## PawnKind

PawnKind 수준에서도 Ideology를 위한 특별한 호환성 설정은 필요하지 않습니다.

## 세력과 문화

NPC 세력은 필수 또는 금지 밈과 교리를 지정해 커스터마이즈할 수 있습니다.

```xml
<FactionDef>
  <defName>MyCustomFaction</defName>

  <!-- ideoligion customization fields go here -->

</FactionDef>
```

모든 `MemeDef`와 `PreceptDef` 참조에는 `MayRequire`를 붙이는 것이 좋습니다. 그렇지 않으면 플레이어가 Ideology를 설치하지 않았을 때 참조 오류가 발생합니다.

<table>
<thead>
<tr><th align="left">설정</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<requiredMemes>
  <li MayRequire="Ludeon.RimWorld.Ideology">Individualist</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">Loyalist</li>
</requiredMemes>
```
</td><td>
(선택 사항) 이 세력에 반드시 포함되어야 하는 밈을 지정합니다.
</td></tr>
<tr><td>

```xml
<allowedMemes>
  <li MayRequire="Ludeon.RimWorld.Ideology">Transhumanist</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">Proselytizer</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">HumanPrimacy</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">NaturePrimacy</li>
</allowedMemes>
```
</td><td>
(선택 사항) 지정하면 이 목록에 있는 밈만 무작위 선택 대상이 됩니다. 단, <code>requiredMemes</code>는 이 목록을 무시하고 적용되므로 두 목록에 중복해서 넣을 필요는 없습니다.
</td></tr>
<tr><td>

```xml
<disallowedMemes>
  <li MayRequire="Ludeon.RimWorld.Ideology">Supremacist</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">PainIsVirtue</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">Nudism</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">Raider</li>
</disallowedMemes>
```
</td><td>
(선택 사항) 이 세력에서 사용하지 않아야 하는 밈을 지정합니다. 이 목록은 <code>requiredMemes</code>와 <code>allowedMemes</code>보다 우선하므로, 같은 밈을 그쪽에 함께 넣어도 결국 제외됩니다.
</td></tr>
<tr><td>

```xml
<disallowedPrecepts>
  <li MayRequire="Ludeon.RimWorld.Ideology">ApparelDesired_Strong_Subordinate</li>
  <li MayRequire="Ludeon.RimWorld.Ideology">ApparelDesired_Soft_Subordinate</li>
</disallowedPrecepts>
```
</td><td>
(선택 사항) 이 세력에서 사용하지 않아야 하는 교리를 지정합니다.
</td></tr>
<tr><td>

```xml
<structureMemeWeights>
  <Structure_Animist MayRequire="Ludeon.RimWorld.Ideology">4</Structure_Animist>
  <Structure_TheistEmbodied MayRequire="Ludeon.RimWorld.Ideology">1</Structure_TheistEmbodied>
  <Structure_TheistAbstract MayRequire="Ludeon.RimWorld.Ideology">1</Structure_TheistAbstract>
  <Structure_Archist MayRequire="Ludeon.RimWorld.Ideology">1</Structure_Archist>
</structureMemeWeights>
```
</td><td>
(선택 사항) 지정하면 여기 적은 구조 밈만 허용되며, 각 구조 밈의 상대 가중치도 함께 설정됩니다. 이 가중치는 `MemeDef`의 <code>randomizationSelectionWeightFactor</code>에 곱해지며, 기본값은 <code>1.0</code>입니다.
</td></tr>
</tbody>
</table>
