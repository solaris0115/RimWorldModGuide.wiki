# 머리카락 설정

이 페이지의 모든 태그는 `hairSettings` 태그 안에 들어갑니다.
```xml
        <hairSettings>

        </hairSettings>
```

먼저 해당 종족에 머리카락이 존재하는지부터 정의합니다. *(인간: `true`)*
```xml
            <hasHair>true</hasHair>
```

폰의 머리카락이 몇 살부터 희어지는지도 정의할 수 있습니다. *(인간 기본값 기준 예시)*
```xml
            <getsGreyAt>50</getsGreyAt> 
```

커스텀 `hairTags`를 설정하는 것도 가능합니다. 해당 태그는 `HairDef` 쪽에도 맞춰 지정해야 합니다.  
*주의: 이 설정은 세력의 `hairTags`를 덮어씁니다.*
```xml
            <hairTags>
                <li>exampleTagHair</li>
            </hairTags>
```

```xml
            <shader>Cutout</shader>
```

## 최종 HairSettings 예시
```xml
        <hairSettings>
            <hasHair>true</hasHair>
            <getsGreyAt>50</getsGreyAt>
            <hairTags>
                <li>exampleTagHair</li>
            </hairTags>
        </hairSettings>
```
