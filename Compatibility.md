이 설정들은 바닐라 게임 메커니즘에 직접 영향을 주지는 않습니다. 대신 다른 모드들이 외계 종족 호환성을 판단할 때 사용합니다. 종족이 이 항목들 기준으로 인간과 다르지 않다면 호환성 플래그를 굳이 지정할 필요는 없으며, 생략된 필드에는 인간 기본값이 사용됩니다.

**C# 모더용 참고**: 이 필드들은 private이며 virtual 프로퍼티 뒤에 감춰져 있으므로, 직접 Compatibility 설정의 하위 클래스를 만들어 재정의할 수 있습니다. 각 필드에는 `Pawn`을 인수로 받는 Pawn 메서드 버전도 있어서, 폰이 해당 플래그에 실제로 해당하는지 더 복잡한 로직으로 판단해야 할 경우 그것도 재정의할 수 있습니다.

호환성 플래그는 `<code>ThingDef.ThingDef_AlienRace</code>`의 `<code>alienRace</code>` 태그 안에 정의해야 합니다.

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <compatibility>
      <!-- Compatibility flags go here -->
    </compatibility>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

## 호환성 플래그

<table>
<thead>
<tr><th align="left">설정</th><th align="left">인간 기본값</th><th align="left">설명</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<isFlesh>true</isFlesh>
```
</td><td>
<code>true</code>
</td><td>
종족이 유기질 육체를 지녔다면 `true`여야 합니다.
</td></tr>
<tr><td>

```xml
<isSentient>true</isSentient> 
```
</td><td>
<code>true</code>
</td><td>
종족이 지성을 지니고 자유 의지를 가진 존재라면 `true`여야 합니다.
</td></tr>
<tr><td>

```xml
<hasBlood>true</hasBlood>
```
</td><td>
<code>true</code>
</td><td>
종족이 유기질 혈액을 지녔다면 `true`여야 합니다.
</td></tr>
</tbody>
</table>
