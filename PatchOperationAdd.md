# PatchOperationAdd
데이터를 추가하는 작업입니다. 지정된 경로에 Value의 내용을 추가합니다.  
  
예를 들어 전기 난로는 기본적으로 연료를 먹지 않습니다.  
하지만 이것이 전기와 연료 모두 필요하도록 만드려면 다음과 같이 패치 작업을 수행해야 합니다.  
```xml
<ThingDef ParentName="BuildingBase">
	<defName>Heater</defName>
	<label>heater</label>
	 . . .
	<comps>
		<li Class="CompProperties_Power">
			<compClass>CompPowerTrader</compClass>
			<basePowerConsumption>175</basePowerConsumption>
			<shortCircuitInRain>true</shortCircuitInRain>
		</li>
		<!-- 이곳에 연료를 소모하는 컴포넌트를 추가해야합니다. -->
		<li Class="CompProperties_Flickable"/>
		<li Class="CompProperties_TempControl">
			<energyPerSecond>21</energyPerSecond>
		</li>
		<li Class="CompProperties_Glower">
			<glowRadius>3</glowRadius>
			<glowColor>(255,150,100,0)</glowColor>
		</li>
		<li Class="CompProperties_Breakdownable"/>
	</comps>
</ThingDef>
```

```xml
<Operation Class="PatchOperationAdd">
	<xpath>*/ThingDef[defName="Heater"]/comps</xpath>
	<value>
		<li Class="CompProperties_Refuelable">
			<fuelConsumptionRate>10.0</fuelConsumptionRate>
			<fuelCapacity>20.0</fuelCapacity>
			<fuelConsumptionPerTickInRain>0.0006</fuelConsumptionPerTickInRain>
			<fuelFilter>
				<thingDefs>
					<li>WoodLog</li>
				</thingDefs>
			</fuelFilter>
		</li>
	</value>
</Operation>
```

### 결과
```xml
<ThingDef ParentName="BuildingBase">
	<defName>Heater</defName>
	<label>heater</label>
	 . . .
	<comps>
		<li Class="CompProperties_Power">
			<compClass>CompPowerTrader</compClass>
			<basePowerConsumption>175</basePowerConsumption>
			<shortCircuitInRain>true</shortCircuitInRain>
		</li>
		<li Class="CompProperties_Flickable"/>
		<li Class="CompProperties_TempControl">
			<energyPerSecond>21</energyPerSecond>
		</li>
		<li Class="CompProperties_Glower">
			<glowRadius>3</glowRadius>
			<glowColor>(255,150,100,0)</glowColor>
		</li>
		<li Class="CompProperties_Breakdownable"/>
		<li Class="CompProperties_Refuelable">
			<fuelConsumptionRate>10.0</fuelConsumptionRate>
			<fuelCapacity>20.0</fuelCapacity>
			<fuelConsumptionPerTickInRain>0.0006</fuelConsumptionPerTickInRain>
			<fuelFilter>
				<thingDefs>
					<li>WoodLog</li>
				</thingDefs>
			</fuelFilter>
		</li>
	</comps>
</ThingDef>
```

## 주의사항
PatchOperationAdd을 적용하기 전에 목표로 하는 데이터의 부모정의도 살펴봐야 합니다.  

예를들어 미니건이 손상되면 삼단로켓이나 축전지처럼 몇초후 폭발하도록 만드려 합니다.  
```xml
<!-- 미니건 정의 comps가 없다. -->
<ThingDef ParentName="BaseHumanMakeableGun">
	<defName>Gun_Minigun</defName>
	<label>minigun</label>
	...
	<costList>
		<Steel>160</Steel>
		<ComponentIndustrial>20</ComponentIndustrial>
	</costList>
	...
</ThingDef>
```
```xml
<!-- 폭발 컴포넌트 둠스데이,삼단로켓,축전지 참고-->
<comps>
	<li Class="CompProperties_Explosive">
		<explosiveRadius>2.66</explosiveRadius>
		<explosiveDamageType>Bomb</explosiveDamageType>
		<requiredDamageTypeToExplode>Flame</requiredDamageTypeToExplode>
	</li>
</comps>
```
아래와 같이 패치명령을 만들었습니다.
```xml
<Operation Class="PatchOperationAdd">
	<xpath>*/ThingDef[defName="Gun_Minigun"]</xpath>
	<value>
		<comps>
			<li Class="CompProperties_Explosive">
				<explosiveRadius>2.66</explosiveRadius>
				<explosiveDamageType>Bomb</explosiveDamageType>
				<requiredDamageTypeToExplode>Flame</requiredDamageTypeToExplode>
			</li>
		</comps>
	</value>
</Operation>
```

위와 같이 명령을 실행하면 <comps> 노드가 중복되었다고 오류를 출력합니다.   
이유는 미니건의 부모정의파일인 BaseGunWithQuality에 이미 comps가 정의 되어 있기 때문입니다.  

```xml
<!-- baseWeapon.xml참고 -->
<ThingDef Name="BaseGunWithQuality" Abstract="True" ParentName="BaseGun">
	<comps><!-- 이미 정의되어 있는 comps -->
		<li>
			<compClass>CompQuality</compClass>
		</li>
	</comps>
</ThingDef>
```

따라서 중복 문제를 해결하기 위해서 아래와 같이 패치를 만들어야합니다.  
```xml
<Operation Class="PatchOperationAdd">
	<xpath>*/ThingDef[defName="Gun_Minigun"]/comps</xpath>
	<value>
		<li Class="CompProperties_Explosive">
			<explosiveRadius>2.66</explosiveRadius>
			<explosiveDamageType>Bomb</explosiveDamageType>
			<requiredDamageTypeToExplode>Flame</requiredDamageTypeToExplode>
		</li>
	</value>
</Operation>
```

Add뿐만 아니라 다른 패치작업 또한 부모 정의내용까지 확인을 해야합니다.  
패치 작업은 파일로 존재하는 XML파일이 아닌 모든 정의를 한번에 읽어 각 개체를 만들기 때문에 추상화된 상위 데이터에 노드가 존재하는지를 확인해야 오류를 피할 수 있습니다.   
