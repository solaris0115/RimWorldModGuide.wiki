# PatchOperationAttributeRemove
대상노드에 애트리뷰트를 제거합니다.  

```xml
<ThingDef Name="BaseWeapon" Abstract="True">
	<defName>ExampleDef</defName>
	<label>Example</label>
</ThingDef>

<Operation Class="PatchOperationAttributeRemove">
	<xpath>*/ThingDef[defName="ExampleDef"]</xpath>
	<attribute>Abstract</attribute>
</Operation> 
```
## 결과
```xml
<ThingDef Name="BaseWeapon">
	<defName>ExampleDef</defName>
	<label>Example</label>
</ThingDef>
```




