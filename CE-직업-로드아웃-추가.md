### 로드아웃 
림월드에는 NPC용 다양한 직업이 존재합니다. `공병이나 척탄병, 용병 총잡이, 용병 저격수`와 같은 것들 입니다. CE모드로 인해 로드아웃이 확장되기 때문에 각 직업별 로드아웃에 대한 로드아웃이 필요합니다.


### LoadoutPropertiesExtension

```xml
<Operation Class="PatchOperationAddModExtension">
    <xpath>/PawnKindDefs/PawnKindDef[defName="MercenaryHeavy"]</xpath>
    <value>
      <li Class="CombatExtended.LoadoutPropertiesExtension">
        <primaryMagazineCount>
          <min>1</min>
          <max>4</max>
        </primaryMagazineCount>
        <forcedSidearm>
          <sidearmMoney>
            <min>150</min>
            <max>350</max>
          </sidearmMoney>
          <weaponTags>
            <li>CE_SMG</li>
          </weaponTags>
          <magazineCount>
            <min>0</min>
            <max>1</max>
          </magazineCount>
        </forcedSidearm>
        <shieldMoney>
          <min>500</min>
          <max>1400</max>
        </shieldMoney>
        <shieldTags>
          <li>OutlanderShield</li>
        </shieldTags>
        <shieldChance>0.9</shieldChance>
        <sidearms>
          <li>
            <generateChance>0.5</generateChance>
            <sidearmMoney>
              <min>60</min>
              <max>150</max>
            </sidearmMoney>
            <weaponTags>
              <li>CE_Sidearm_Melee</li>
            </weaponTags>
          </li>
        </sidearms>
      </li>
    </value>
  </Operation>
```
로드아웃을 위한 CE 데이터는 LoadoutPropertiesExtension을 통해 추가됩니다. 모든 파라메터는 선택적이지만 `primaryMagazineCount`이 지정되지 않으면 탄약이 없는 폰이 나갈 수 있습니다.


**primaryMagazineCount**: 주무기에 대한 탄약의 양을 정합니다. CE무기는 생성시 장전되있지 않습니다. 다음 주무기의 사용가능한 탄들 중 랜덤으로 하나를 고르게 되고 이후 이것을 장전한 뒤 해당 수치만큼의 여분탄창을 만들어냅니다.[탄약 200발이면 재장전완료후 여분탄약200발 생성함]  

만약 수류탄이나 로켓발사기와 같이 일회성 무기의 경우 해당 갯수만큼의 무기를 여분으로 갖게됩니다.  

**forcedSidearm**: 이 보조무기는 다른것보다 항상 우선적으로 생성됩니다. 




















