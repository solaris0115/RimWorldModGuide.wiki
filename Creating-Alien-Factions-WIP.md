**경고:** 이 페이지는 작성 시점 기준으로 이미 6년 전 문서이며, 현재는 관리되지 않고 있습니다. 여기까지 찾아오셨다면 이 문서의 정보가 오래되었을 가능성이 높다는 점을 염두에 두세요. 나중에는 메인 RimWorld 위키의 튜토리얼로 대체될 예정입니다.

외계인이 캐릭터 생성 화면이나 난민/노예 이벤트에서만 무작위로 등장하게 두는 대신, 바닐라 XML만으로 특정 외계 종족 전용 세력을 만들 수 있습니다. 이 튜토리얼에서는 커스텀 플레이어 세력의 `defName`으로 `PlayerAlienColony`를 사용하겠습니다. `<PawnKindDef>` 아래에 다음 내용을 추가하세요.
```xml
<defaultFactionType>PlayerAlienColony</defaultFactionType>
```

### 플레이어 세력 Def
먼저 우리만의 세력을 작성해 봅시다.
```xml
<FactionDef ParentName="PlayerFactionBase">
    <defName>PlayerAlienColony</defName>
    <label>Example Aliens</label>
    <description>Your community of your own alien race.</description>
    <isPlayer>true</isPlayer>
    <basicMemberKind>Alien</basicMemberKind>
    <pawnsPlural>aliens</pawnsPlural>
```
다음은 `<factionBaseNameMaker>NamerFactionBasePlayerColony</factionBaseNameMaker>`입니다. 이 기본 변수는 플레이어 세력용 이름 목록에서 이름을 가져옵니다. 이 필드에서 사용할 수 있는 바닐라 변수는 다음과 같습니다.
```
NamerFactionBasePlayerColony
NamerFactionOutlander
NamerFactionPirate
NamerFactionTribal
NamerFactionSpacer
```
커스텀 이름 목록을 만드는 방법은 이 튜토리얼 뒤쪽에서 다룹니다.

고정 이름을 쓰고 싶다면 `<fixedName></fixedName>`을 사용할 수도 있습니다. 여기서는 이 방식을 선택하겠습니다.
```xml
<fixedName>Alien Colony</fixedName>
```

다음은 기술 수준입니다. 자기보다 높은 단계의 기술을 연구할 때 연구 속도가 얼마나 느려질지를 결정합니다. `<techLevel>`에 들어갈 수 있는 바닐라 변수는 아래와 같습니다.
```
Undefined
Animal
Neolithic
Medieval
Industrial
Spacer
Ultra
Transcendent
```
여기서는 외계 종족의 기술 수준을 `Neolithic`으로 두겠습니다.
```xml
<techLevel>neolithic</techLevel>
```

그다음은 뒷이야기 카테고리입니다. *참고: 이 값은 `<AlienRace.ThingDef_AlienRace>` 아래의 `<backstoryCategory>`로 덮어써집니다.* 예시에서는 다음처럼 작성하겠습니다.
```xml
<backstoryCategory>ExampleAlienBackstory</backstoryCategory>
```
참고로 바닐라에서 쓰는 변수 목록은 다음과 같습니다.
```
Civil
Raider
Slave
Tribal
```

`<pawnNameMaker>`는 기본적으로 `<factionBaseNameMaker>`와 비슷하게 동작합니다. 다만 이쪽은 필수는 아니며, 비워 두면 게임이 기본 이름 목록에서 골라 사용합니다. 바닐라 변수는 하나뿐입니다.
```xml
<pawnNameMaker>NamerPersonTribal</pawnNameMaker>
```

다음 부분은 일단 그대로 두겠습니다. 이 값들은 월드/행성 지도에서 세력에 표시될 아이콘을 정합니다. 다른 아이콘이나 이미지를 쓰고 싶다면 자유롭게 교체해도 됩니다.
```xml
<expandingIconTexture>World/WorldObjects/Expanding/Town</expandingIconTexture>
<homeIconPath>World/WorldObjects/TribalFactionBase</homeIconPath>
```

시작 연구 태그는 게임 시작 시 어떤 연구를 완료한 상태로 둘지를 결정합니다. 예를 들어 신석기 부족은 *complex clothing*은 직접 연구해야 하지만, *pemmican*은 처음부터 가지고 시작합니다. 여기에는 `ClassicStart`와 `TribalStart` 두 가지 변수를 사용할 수 있습니다.
```xml
<startingResearchTags>
<li>TribalStart</li>
</startingResearchTags>
```

헤어 태그는 세력이 사용할 머리카락 세트를 정의합니다. *참고: RimWorld core defs의 misc 항목에 있는 hair defs를 이용하면 커스텀 헤어 세트도 만들 수 있습니다.* 바닐라 변수 목록은 다음과 같습니다.
```Punk
Rural
Tribal
Urban
```
더 다양한 외형을 원한다면 여러 헤어 목록을 함께 넣어도 됩니다.
```xml
<hairTags>
<li>Tribal</li>
<li>Urban</li>
</hairTags>
```

`<apparelStuffFilter>`는 해당 세력의 옷이 주로 어떤 재료로 만들어질지를 정합니다. 예시는 아래와 같습니다.
```xml    
<apparelStuffFilter>
<thingDefs>
<li>Cloth</li>
<li>Synthread</li>
<li>DevilstrandCloth</li>
<li>Hyperweave</li>
</thingDefs>
</apparelStuffFilter>
```

이제 기본 설정은 끝났습니다. 전체 코드를 한 번에 보면 아래와 같습니다.
```xml
<FactionDef ParentName="PlayerFactionBase">
    <defName>PlayerAlienColony</defName>
    <label>Example Aliens</label>
    <description>Your community of your own alien race.</description>
    <isPlayer>true</isPlayer>
    <basicMemberKind>Alien</basicMemberKind>
    <pawnsPlural>aliens</pawnsPlural>
<fixedName>Alien Colony</fixedName>
<techLevel>neolithic</techLevel>
<backstoryCategory>ExampleAlienBackstory</backstoryCategory>
<pawnNameMaker>NamerPersonTribal</pawnNameMaker>
<expandingIconTexture>World/WorldObjects/Expanding/Town</expandingIconTexture>
<homeIconPath>World/WorldObjects/TribalFactionBase</homeIconPath>
<startingResearchTags>
<li>TribalStart</li>
</startingResearchTags>
<hairTags>
<li>Tribal</li>
<li>Urban</li>
</hairTags>
<apparelStuffFilter>
<thingDefs>
<li>Cloth</li>
<li>Synthread</li>
<li>DevilstrandCloth</li>
<li>Hyperweave</li>
</thingDefs>
</apparelStuffFilter>
</FactionDef>
```

### 시나리오
우리가 만든 커스텀 세력으로 실제 플레이하려면, 그 세력을 선택할 수 있는 시나리오가 필요합니다. 다행히 시나리오는 게임 안에서 직접 편집할 수도 있고 XML로 작성할 수도 있습니다. 새 게임을 시작할 때 시나리오 편집기 버튼을 누르고 편집 모드를 켠 뒤, `player faction` 항목을 우리가 만든 커스텀 세력으로 바꾸면 됩니다. 시나리오에서는 세력이 어떤 연구를 시작부터 보유할지 정할 수 있고, 특정 연구를 아예 금지하는 것도 가능합니다. 또 사냥이나 수확 같은 활동을 막아서, 해당 종족이 농업이나 사냥에만 의존하도록 만들 수도 있습니다.


***

### NPC 세력 Def
외계 종족을 플레이어 세력이 아니라 NPC로 만들고 싶을 수도 있습니다. 예를 들어 플레이어 식민지를 습격하거나 거래하러 오는 식으로요. 아래는 바닐라 세력의 예시입니다.
```xml
  <FactionDef>
		<defName>Outlander</defName>
		<label>outlander union</label>
    <description>These people have lived here for decades or centuries, and have lost most of the technology that brought them to this world. They usually work with simple mechanical tools and defend themselves with advanced gunpowder weapons.\n\nThey are concerned with the practical matters of trade, trust, and survival.</description>
    <pawnsPlural>outlanders</pawnsPlural>
    <factionBaseSelectionWeight>1</factionBaseSelectionWeight>
    <requiredCountAtGameStart>1</requiredCountAtGameStart>
    <canMakeRandomly>true</canMakeRandomly>
    <raidCommonality>100</raidCommonality>
    <canSiege>true</canSiege>
    <canStageAttacks>true</canStageAttacks>
    <leaderTitle>mayor</leaderTitle>
    <expandingIconTexture>World/WorldObjects/Expanding/Town</expandingIconTexture>
    <colorSpectrum>
      <li>(0.64, 0.42, 0.36)</li>
      <li>(0.47, 0.5, 0.91)</li>
    </colorSpectrum>
    <startingGoodwill>
      <min>10</min>
      <max>40</max>
    </startingGoodwill>
		<factionNameMaker>NamerFactionOutlander</factionNameMaker>
		<factionBaseNameMaker>NamerFactionBaseOutlander</factionBaseNameMaker>
		<techLevel>Industrial</techLevel>
		<backstoryCategory>Civil</backstoryCategory>
		<hairTags>
			<li>Rural</li>
		</hairTags>
    <naturalColonyGoodwill>
      <min>-60</min>
      <max>0</max>
    </naturalColonyGoodwill>
    <caravanTraderKinds>
      <li>Caravan_Outlander_BulkGoods</li>
      <li>Caravan_Outlander_CombatSupplier</li>
      <li>Caravan_Outlander_Exotic</li>
      <li>Caravan_Outlander_PirateMerchant</li>
    </caravanTraderKinds>
    <visitorTraderKinds>
      <li>Visitor_Outlander_Standard</li>
    </visitorTraderKinds>
    <factionBaseTraderKinds>
      <li>FactionBase_Outlander_Standard</li>
    </factionBaseTraderKinds>
    <allowedArrivalTemperatureRange>
      <min>-40</min>
      <max>45</max>
    </allowedArrivalTemperatureRange>
    <pawnGroupMakers>
      <li>
        <kindDef>Normal</kindDef>
        <options>
          <Villager>50</Villager>
          <TownGuard>250</TownGuard>
          <TownCouncilman>250</TownCouncilman>
          <GrenadierDestructive>50</GrenadierDestructive>
          <MercenaryGunner>100</MercenaryGunner>
          <MercenarySlasher>100</MercenarySlasher>
        </options>
      </li>
      <li>
        <kindDef>Trader</kindDef>
        <traders>
          <TownTrader>1</TownTrader>
        </traders>
        <carriers>
          <Muffalo>1</Muffalo>
          <Dromedary>1</Dromedary>
        </carriers>
        <guards>
          <TownGuard>250</TownGuard>
          <GrenadierDestructive>50</GrenadierDestructive>
          <MercenaryGunner>100</MercenaryGunner>
          <MercenarySlasher>100</MercenarySlasher>
        </guards>
      </li>
      <li>
        <kindDef>FactionBase</kindDef>
        <options>
          <Villager>50</Villager>
          <TownGuard>250</TownGuard>
          <TownCouncilman>250</TownCouncilman>
          <GrenadierDestructive>50</GrenadierDestructive>
          <MercenaryGunner>100</MercenaryGunner>
          <MercenarySlasher>100</MercenarySlasher>
        </options>
      </li>
    </pawnGroupMakers>
    <homeIconPath>World/WorldObjects/DefaultFactionBase</homeIconPath>
  </FactionDef>
```
보면 알 수 있듯, 플레이어 세력용 Def와 겹치는 부분이 많지만 새롭게 등장하는 항목도 일부 있습니다.
**\[작성 중\]**


### 커스텀 Name Maker Def
폰과 세력에 쓸 커스텀 이름 목록을 만드는 항목입니다.
**\[추후 작성 예정\]**
