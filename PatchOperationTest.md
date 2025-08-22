# PatchOperationTest
`PatchOperationTest`는 단일적으로 사용되지 않는 명령입니다.  
이것은 조건 검사를 위해 사용됩니다.  
프로그래밍을 해보신 분이라면 `PatchOperationSequence`와 연계하여 조건 검사 후 패치를 처리하는 것에 대해 익숙하실 것입니다.  

다음은 글루미 가구모드의 베지터블 가든의 호환성 패치입니다.
기본적으로 가구모드와 VGP모드는 서로 동일한 정의에 대해 접근하기 때문에 안전하게 패치하기 위해서 검사를 할 필요성이 있습니다.  

```xml
<Operation Class="PatchOperationSequence">
	<success>Always</success>
	<operations>
		<!-- FermentingBarrel이 존재한다면 -->
		<li Class="PatchOperationTest">
			<xpath>Defs/ThingDef[defName = "FermentingBarrel"]/graphicData</xpath>
		</li>
		<!--  FermentingBarrel 그래픽 데이터 교체 -->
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

