# PatchOperationReplace
대상의 값을 수정합니다.  
주로 다른 모드의 스킨을 변경하거나 데이터를 교체할때 쓰입니다.  
경로로 지정된 말단 노드를 통째로 교체합니다.  
*/ExampleDef[defName="Example"]/exampleNode과 같이 지정되면 exampleNode태그를 지우고 Value사이의 값으로 완전히 교체합니다.  

```xml
<ExampleDef>
    <defName>Example</defName>
    <exampleNode>Some text</exampleNode>
    <exampleList />
</ExampleDef>

<Operation Class="PatchOperationReplace">
    <xpath>*/ExampleDef[defName="Example"]/exampleNode</xpath>
    <value>
        <anotherExample>An alternate node</anotherExample>
    </value>
</Operation>
```
## 결과
```xml
<ExampleDef>
    <defName>Example</defName>
    <anotherExample>An alternate node</anotherExample>
    <exampleList />
</ExampleDef>
```

## 주의사항
부모 정의를 고려하여 교체해야합니다.  