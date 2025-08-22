# PatchOperationAttributeSet
대상노드에 애트리뷰트를 설정합니다. 

```xml
<ThingDef Name="BaseWeapon" Abstract="True">
	<defName>ExampleDef</defName>
	<label>Example</label>
</ThingDef>

<Operation Class="PatchOperationAttributeSet">
	<xpath>*/ThingDef[defName="ExampleDef"]</xpath>
	<attribute>Name</attribute>
	<value>BaseRangeWeapon</value>
</Operation> 
```
## 결과
```xml
<ThingDef Name="BaseRangeWeapon" Abstract="True">
	<defName>ExampleDef</defName>
	<label>Example</label>
</ThingDef>
```




