Humanoid Alien Races 프레임워크를 사용하면 직접 코드를 작성하지 않고도 외계 종족을 쉽게 만들 수 있습니다. 다만 외계 종족 제작 자체는 여전히 비교적 고급 주제이므로, 먼저 RimWorld 메인 위키의 튜토리얼 섹션에서 아래 항목들을 읽거나 복습해 두는 것을 강력히 권장합니다.

* [모드 폴더 구조](https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_folder_structure) - 모드 폴더를 만드는 방법과, RimWorld가 파일을 올바르게 읽을 수 있도록 어디에 배치해야 하는지 설명합니다.
* XML Defs (링크 예정)

## 중요한 팁

* HAR 프레임워크의 대부분 기능은 생략하면 인간 기본값으로 되돌아갑니다. 어떤 항목이 무슨 역할인지 확신이 없거나 꼭 필요한지 모르겠다면, 게임이 오류를 내기 전까지는 일단 빼두는 편이 좋습니다.

# 첫 단계

커스텀 종족을 만드는 첫 번째 이정표는 HAR의 커스텀 하위 클래스인 `AlienRace.ThingDef_AlienRace`를 사용해 종족 Def를 만들고, 최소 하나의 `PawnKindDef`를 정의하는 것입니다.

## `AlienRace.ThingDef_AlienRace`

이 클래스는 외계 종족의 기본 능력치와 설정을 나타냅니다. 이번 예시에서는 `Human`을 상속할 텐데, 이렇게 하면 일반 인간 Def의 기본 능력치를 그대로 상속받을 수 있습니다.

```xml
<AlienRace.ThingDef_AlienRace ParentName="Human">
    <defName>ExampleAlien</defName>
    <label>example alien</label>
    <description>This is an example alien race that was created for the wiki tutorial.</description>
</AlienRace.ThingDef_AlienRace>
```

인간과 많이 다른 종족을 만들려는 숙련 사용자라면 `BasePawn`을 상속하는 편이 값을 재정의하기 더 쉬울 수 있습니다. 다만 그만큼 직접 채워 넣어야 할 누락 값도 더 많아지므로, 종족이 제대로 동작하기 전까지 손봐야 할 항목이 늘어납니다.

## `PawnKindDef`

`PawnKindDef`는 종족의 미리 정해진 스폰 구성을 정의하는 Def입니다. 개발자 모드에서 해당 종족의 폰을 생성하려면 최소 하나는 반드시 필요합니다.

```xml
<PawnKindDef ParentName="BasePlayerPawnKind">
    <defName>ExampleAlienColonist</defName>
    <label>colonist</label>
    <race>ExampleAlien</race>
    <defaultFactionType>PlayerColony</defaultFactionType>

    <!-- This is a required field. 13~21 is the default value for Crashlanded player colonists. -->
    <initialResistanceRange>13~21</initialResistanceRange>
</PawnKindDef>
```

앞과 마찬가지로, 일부 기본값을 상속받기 위해 바닐라의 `BasePlayerPawnKind`를 부모로 사용합니다.

## 테스트해 보기

이 단계까지 왔다면 이제 RimWorld에서 모드를 불러오고, 개발자 도구에서 "Spawn Pawn"을 선택한 뒤 `ExampleAlienColonist`를 고르고 맵을 클릭해 해당 `PawnKind`의 폰을 생성할 수 있어야 합니다. 종족 기능은 한 번에 하나씩 추가하거나 활성화하고, 그때마다 바로 테스트하는 것을 강력히 권장합니다. 여러 기능을 한꺼번에 켰다가 게임 로딩이 멈추면, 어디가 잘못됐는지 찾기가 훨씬 어려워집니다.

![Dev Mode Screenshot 1](https://i.imgur.com/N01k514.png)  
![Arrow](https://i.imgur.com/KtCisWJ.png)  
![Dev Mode Screenshot 2](https://i.imgur.com/xnJ3Py3.png)  
![Arrow](https://i.imgur.com/KtCisWJ.png)  
![Dev Mode Screenshot 3](https://i.imgur.com/SLBArh1.png)  
![Arrow](https://i.imgur.com/KtCisWJ.png)  
![Dev Mode Screenshot 4](https://i.imgur.com/uWZ8Pue.png)

## 예시 종족 저장소

위 예제를 실제로 동작하는 형태로 정리하고, 이해를 돕기 위한 추가 주석까지 포함한 저장소가 [여기](https://github.com/Aelanna/ExampleAlienRace)에 있습니다.

# 다음 단계

종족의 기본 뼈대를 만들었다면, 이제 HAR의 구체적인 기능들로 들어갈 수 있습니다. 모딩 자체가 처음이라면 [[새 모더를 위한 팁과 자료|New-Modder-Tips-and-Resources]] 문서도 꼭 함께 읽어 보세요.

## 중급 주제

아래는 Humanoid Alien Races의 핵심 기능들로, 종족의 개성을 만드는 데 가장 자주 사용되는 항목들입니다.

* [[일반 설정|General-Settings]] - 종족의 핵심 기능 대부분을 설정합니다. 색상 채널, 신체 애드온(추가로 그려지는 텍스처), 연령 설정 등이 포함됩니다.
* [[그래픽 경로|Graphic-Paths]] - 머리, 몸, 해골, 골격에 커스텀 그래픽을 사용할 수 있게 해 줍니다.
* [[스타일 설정|Style-Settings]] - (1.3) 머리카락, 수염, 문신 카테고리를 추가, 제한, 비활성화할 수 있습니다.
* [[생각 설정|Thought-Settings]] - 생각을 제한하거나 대체할 수 있습니다.
* [[관계 설정|Relation-Settings]] - 특정 가족 관계가 생성될 확률을 비활성화하거나 조정할 수 있고, 특정 관계의 이름도 바꿀 수 있습니다.
* [[종족 제한|Race-Restriction]] - 연구 프로젝트, 의류, 무기, 건물, 제조법, 식물, 특성, 음식, 동물 조련, `WorkGiver`를 허용하거나 금지할 수 있습니다. 또한 당신의 종족 구성원이 식민지에 합류했을 때 발동하는 Learning Helper 항목도 추가할 수 있습니다.
* [[호환성|Compatibility]] - 특정 모드와의 호환성을 위해 종족의 일부 속성을 설정할 수 있습니다.
* [[뒷이야기|Backstories]] - 종족 전용 뒷이야기를 만들 수 있습니다.
* [[PawnBios|PawnBioDef]] - 이름과 뒷이야기가 정해진 종족 전용 고정 캐릭터를 만들 수 있습니다.
* [[Royalty 호환성|Royalty-Compatibility]] - 종족을 Royalty DLC 메커니즘과 호환되게 만드는 방법을 설명합니다.
* [[기타|Misc]] - 커스텀 종족을 위한 추가 커스터마이즈 옵션입니다.

## 고급 주제

* (PH) 커스텀 세력 만들기
