# PatchOperationReplace
대상의 값을 수정합니다.  경로로 지정된 말단 노드를 통째로 교체합니다.  
주로 다른 모드의 스킨을 변경하거나 데이터를 교체할때 쓰입니다.  

*/ExampleDef[defName="Example"]/exampleNode과 같이 지정되면 exampleNode태그를 지우고 Value사이의 값으로 완전히 교체합니다.  


## 예시 1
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
## 예시2
```xml
만약 술통이 존재한다면 술통의 그래픽정보(스킨)을 교체하는 명령을 수행합니다. 
	<Operation Class="PatchOperationSequence">
		<success>Always</success>
		<operations>
			<li Class="PatchOperationTest">
				<xpath>Defs/ThingDef[defName = "FermentingBarrel"]</xpath>
			</li>
			<li Class="PatchOperationReplace">
				<xpath>*/ThingDef[defName="FermentingBarrel"]/graphicData</xpath>
				<value>
					<graphicData>
						<texPath>Things/Building/Furniture/RGK_orcB</texPath>
						<graphicClass>Graphic_Multi</graphicClass>
						<shaderType>CutoutComplex</shaderType>
						<damageData>
							<rect>(0.05,0.1,0.9,0.9)</rect>
						</damageData>
						<shadowData>
							<volume>(0.75, 0.35, 0.33)</volume>
						</shadowData>
						<drawSize>(2,2)</drawSize>
					</graphicData>
				</value>
			</li>
		</operations>
	</Operation>
```

## 주의사항
부모 정의를 고려하여 교체해야합니다.  