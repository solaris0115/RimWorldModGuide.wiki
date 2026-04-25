다음은 [Royalty DLC](https://store.steampowered.com/app/1149640/RimWorld__Royalty/)와의 호환성을 위한 옵션과 기능입니다.

## 종족

종족이 바닐라의 `Brain` `BodyPartDef`를 사용하지 않는다면, psylink neuroformer는 `Brain`을 직접 대상으로 삼기 때문에 해당 종족에게 사용할 수 없습니다. 다만 작위 수여 의식과 anima tree는 `hediffSet.GetBrain()`을 사용하며, 이는 폰의 `ConsciousnessSource`를 대상으로 하므로 이에 대응하는 장기가 있다면 정상적으로 작동합니다.

## PawnKind

Royalty는 퀘스트 과정에서 Guests와 Mercenaries를 생성할 수 있습니다. 이를 위해 별도 패치를 넣지 않거나 `Real Faction Guests` 같은 모드를 쓰지 않으면, 인간이 외계 종족 장비를 착용한 상태로 생성되는 문제가 생길 수 있습니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
  <Operation Class="PatchOperationFindMod">
    <mods>
      <li>Royalty</li>
    </mods>
    <match Class="PatchOperationSequence">
      <operations>
        <!-- Guests -->
        <li Class="PatchOperationAdd">
          <xpath>Defs/QuestScriptDef/root[@Class="QuestNode_Sequence"]/nodes/li[@Class="QuestNode_IsSet"]/node[@Class="QuestNode_GetRandomPawnKindForFaction"]/choices</xpath>
          <value>
            <li>
              <factionDef>MyRace_CustomFactionDefName</factionDef>
              <pawnKinds>
                <li>MyRace_FirstGuestPawnKind</li>
                <li>MyRace_SecondGuestPawnKind</li>
              </pawnKinds>
            </li>  
          </value>
        </li>
        <!-- Mercenaries -->
        <li Class="PatchOperationAdd">
          <xpath>/Defs/QuestScriptDef/root[@Class="QuestNode_Sequence"]/nodes/li[@Class="QuestNode_GetRandomPawnKindForFaction"]/choices</xpath>
          <value>
            <li>
              <factionDef>MyRace_CustomFactionDefName</factionDef>
              <pawnKinds>
                <li>MyRace_FirstMercPawnKind</li>
                <li>MyRace_SecondMercPawnKind</li>
                <li>MyRace_ThirdMercPawnKind</li>
              </pawnKinds>
            </li>  
          </value>
        </li>
      </operations>
    </match>
  </Operation>
</Patch>
```
이 예시는 `PatchOperationFindMod`와 `PatchOperationSequence`를 사용합니다. 이미 다른 Royalty 호환성 콘텐츠가 있다면 `LoadFolders.xml`을 사용하는 편이 더 나을 수 있습니다. 자세한 내용은 [RimWorld Wiki](https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_folder_structure)를 참고하세요.

## 세력과 문화

Royalty의 Empire 세력은 바닐라 플레이어 세력을 제외한 모든 세력과 영구적인 적대 관계로 설정되어 있습니다. 커스텀 플레이어 세력이 Empire와 우호 관계를 맺고 작위를 받을 수 있게 하려면, Empire 세력의 예외 목록에 해당 세력을 패치해 넣어야 합니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/FactionDef[defName="Empire"]/permanentEnemyToEveryoneExcept</xpath>
    <value>
      <li>MyRace_CustomFactionDefName</li>
    </value>
  </Operation>
</Patch>
```

`LoadFolders.xml`을 사용하지 않는다면, 아래처럼 `PatchOperationFindMod`도 함께 써서 Royalty가 로드된 경우에만 적용되도록 만드는 것이 좋습니다. 자세한 내용은 [RimWorld Wiki](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationFindMod)를 참고하세요.

```xml
<Operation Class="PatchOperationFindMod">
  <mods>
    <li>Royalty</li>
  </mods>
  <match Class="PatchOperationAdd">
    <xpath>Defs/FactionDef[defName="Empire"]/permanentEnemyToEveryoneExcept</xpath>
    <value>
      <li>MyRace_CustomFactionDefName</li>
    </value>
  </match>
</Operation>
```

