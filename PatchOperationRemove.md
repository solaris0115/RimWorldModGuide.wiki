# PatchOperationRemove
해당 경로에 존재하는 노드를 제거합니다.  
```xml
<ExampleDef>
    <defName>Example</defName>
    <exampleNode>Some text</exampleNode>
    <exampleList />
</ExampleDef>
```

```xml
<Operation Class="PatchOperationRemove">
    <xpath>*/ExampleDef[defName="Example"]/exampleNode</xpath>
</Operation>
```
## 결과

```xml
<ExampleDef>
    <defName>Example</defName>
    <exampleList />
</ExampleDef>
```


## 주의사항
Add와 마찬가지로 부모에서 정의된 데이터를 삭제할 수 있습니다.  

```xml
<ThingDef Name="BaseWeapon">
    <exampleNode>Some text</exampleNode>
    <exampleList>
        <li>ABC</li>
        <li>HOS</li>
        <li>JOA</li>
    <exampleList>
</ThingDef >

<ThingDef parentName="BaseWeapon">
    <defName>Example</defName>
    <label>HAHA</label>
</ThingDef >
```
```xml
<Operation Class="PatchOperationRemove">
    <xpath>*/ThingDef [defName="Example"]/exampleList</xpath>
</Operation>
```
## 결과
```xml
<ThingDef parentName="BaseWeapon">
    <exampleNode>Some text</exampleNode>
    <exampleList>
        <li>ABC</li>
        <li>HOS</li>
        <li>JOA</li>
    <exampleList>
    <defName>Example</defName>
    <label>HAHA</label>
</ThingDef >
```
앞 설명에서는 생략했지만 파일상의 정보 말고 게임내 읽어들여진 XML 정보는 부모+자식의 완전한 데이터 세트를 갖고 있습니다.   
따라서 단일 파일내에 해당 노드가 보이진 않지만 게임에서 데이터를 로드하면 부모정의내용의 노드들을 자식들도 갖게 됩니다.  
이점을 유념하셔야 합니다.  
