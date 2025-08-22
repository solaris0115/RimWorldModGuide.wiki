# PatchOperationFindMod
특정 모드의 존재 유무를 확인하여 true,false를 반환합니다.  
단독으로 쓰이지 않고 `PatchOperationSequence`와 연계하여 사용됩니다.  

다음은 글루미 가구모드에서 VGP Drink모드가 존재한다면 술통, 큰술통에 대한 그래픽 패치를 하는 명령입니다.  

```xml
	<Operation Class="PatchOperationFindMod">
		<mods>
			<li>VGP Garden Drinks</li>
		</mods>
		<match Class="PatchOperationSequence">
			<success>Always</success>
			<operations>
				<!-- 바닐라 술통 그래픽패치 -->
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
				<!-- 큰술통 패치 -->
				<li Class="PatchOperationTest">
					<xpath>Defs/ThingDef[defName = "VG_LargeFermentingBarrel"]</xpath>
				</li>
				<li Class="PatchOperationReplace">
					<xpath>Defs/ThingDef[defName = "VG_LargeFermentingBarrel"]/graphicData</xpath>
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
							<drawSize>(4,4)</drawSize>
						</graphicData>
					</value>
				</li>
				<!-- VGP PrecursorBase 정의가 존재하면 와인랙 패치 -->
				<li Class="PatchOperationTest">
					<xpath>*/ThingCategoryDef[defName = "PrecursorBase"]</xpath>
				</li>
				<li Class="PatchOperationAdd">
					<xpath>*/ThingDef[defName = "RKGWineRackB"]/building/defaultStorageSettings/filter/categories</xpath>
					<value>
						<li>VG_Sodas</li>
						<li>VG_Drinks</li>
						<li>PrecursorBase</li>
					</value>
				</li>
			</operations>
		</match>
	</Operation>
```