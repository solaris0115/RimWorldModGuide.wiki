# 새 종족 모더를 위한 팁

1. 커스텀 인간형 종족은 만들기 복잡하고 시간도 많이 듭니다. RimWorld 모딩이 처음이라면, 무기나 의류, 동물처럼 더 단순한 콘텐츠부터 먼저 만들어 보는 것을 강력히 권장합니다. 아래 시스템에 익숙하지 않다면 페이지 아래쪽의 RimWorld 일반 모딩 튜토리얼 링크를 먼저 확인해 보세요: 종족 Def, 종족 프로퍼티, `PawnKindDef`, 세력 Def(종족용 커스텀 세력을 만들 경우), 플레이어 세력(종족용 시작 시나리오를 만들 경우).
2. 위키 전체를 꼭 읽어 보세요. 프레임워크에서 자주 쓰이는 기능은 거의 모두 문서화되어 있어서, 기본적인 질문 대부분은 위키 안에서 답을 찾을 수 있습니다.
3. 전체 구조가 어떻게 연결되는지 감이 잘 안 오거나 실제로 돌아가는 참고 예제가 필요하다면, 단순한 종족 모드를 직접 열어보는 것도 좋습니다: [goudaQuiche의 Rockmen](https://github.com/goudaQuiche/LTF_Rockmen), [Spanky-H의 Bun Race](https://github.com/Spanky-H/BunRace) (주의: 오래된 예제이며 1.3 기준으로도 업데이트되지 않았습니다.)
4. 어떤 기능이 어떻게 작동하는지 헷갈린다면 직접 시험해 보세요. XML은 만져 보면서 감이 잡히는 경우가 많습니다. 도저히 안 될 때는 도움을 요청해도 좋습니다. 결국 시행착오만큼 확실한 방법이 없는 경우도 많습니다.
5. [RimWorld Alien Races 디스코드](http://discord.gg/XMCRj46)에 참여해 보세요. 궁금한 내용을 키워드로 먼저 검색해 보면, 이미 같은 주제로 논의된 기록이 있어서 빠르게 답을 찾는 경우가 많습니다.
6. 같은 키워드로 구글 검색을 해도 유용한 결과가 나오는 경우가 많습니다.
7. 종족 테스트에는 [Quicktest](https://steamcommunity.com/sharedfiles/filedetails/?id=767889064)를 추천합니다. 개발 중인 다른 모드에도 유용하며, RimWorld를 작은 맵과 폰이 있는 상태로 바로 실행해 테스트 속도를 크게 높여 줍니다.
8. 이 페이지 아래에 정리된 다른 자료들도 꼭 함께 확인해 보세요.

## 유용한 파일 위치

바닐라 RimWorld 콘텐츠와 XML Def, 번역 파일(Core 게임과 공식 DLC 포함)은 Steam 설치 폴더 아래 경로에서 찾을 수 있습니다.

    C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\Data\

테스트용으로 모드를 복사해 넣어야 하는 로컬 모드 폴더(Mod Manager와 RimPy가 모드를 저장하는 위치이기도 함)는 다음과 같습니다.

    C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\Mods

Tynan과 Ludeon이 직접 제공한 유용한 모딩 정보:

    C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\ModUpdating.txt

RimWorld 로그 파일 위치입니다. 로그를 공유할 때나, 게임이 로딩 중 크래시해서 메인 메뉴에도 도달하지 못할 때 특히 유용합니다.

    C:\Users\[YourUserName]\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Player.log

## 템플릿

템플릿을 쓰면 실제로 필요하지 않은 설정이 수백 줄씩 딸려오는 경우가 많기 때문에, 빈 종족에서 시작해서 필요한 것만 추가하는 방식을 권장합니다. 처음 모드 폴더를 구성하는 데 도움이 필요하다면 [[시작하기|Getting-Started]] 문서에 빈 종족 예제 링크가 있습니다.

아래 템플릿은 goudaQuiche가 제공한 것이지만, 현재 기준으로는 오래되어 새 종족 프로젝트를 시작하는 데 더 이상 적합하지 않습니다.

* ~~[Race Template](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/1.4/Defs/ThingDefs_Races/HAR_Template.xml.dis)~~
* ~~[Backstories Template](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/1.4/Defs/BackstoryDefs/Backstories_Template.xml)~~

## 아트와 텍스처

* 공식 RimWorld 아트 소스 링크는 [Ludeon 공식 포럼 게시글](https://ludeon.com/forums/index.php?topic=2325.0)에서 찾을 수 있습니다. 공개된 게임 에셋은 Unity asset bundle에 묶여 있어 외부 그래픽 프로그램에서 바로 열 수 없기 때문에, 종족용 신체와 의류 템플릿을 찾을 때 특히 유용합니다.
* [Colouring In Images](https://github.com/seraphile/rimshare/wiki/Colouring-in-Images) - RimWorld가 색상과 컬러 마스크를 어떻게 적용하는지 설명하는 유용한 가이드입니다.
* [Officially Unofficial Guide to Rimworld's Artstyle](https://spdskatr.github.io/RWModdingResources/artstyle) - Tynan이 2017년 GDC에서 발표한 내용을 바탕으로 정리된 RimWorld 아트 스타일 가이드입니다.

## XML 및 C# 모딩

### 일반 모딩 튜토리얼

* [RimWorld Wiki의 Modding Tutorials](https://rimworldwiki.com/wiki/Modding_Tutorials) - 모딩 정보 중 가장 신뢰할 수 있는 출처입니다. 특히 모드 폴더 구조와 Def 구조 같은 기초를 다루기에 좋습니다.
* [Mod Folder Structure](https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_folder_structure) - 모드 폴더를 어떤 구조로 구성해야 하는지 설명합니다.
* [PatchOperations Guide](https://gist.github.com/Zhentar/4a1b71cea45b9337f70b30a21d868782) - 기존 XML Def를 수정하기 위해 PatchOperation을 사용하는 방법을 설명하는 가이드입니다. 바닐라 PatchOperation의 [전체 참고 문서](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations)도 RimWorld Wiki에서 볼 수 있습니다.
* [Plague Gun (1.1)](https://rimworldwiki.com/wiki/Modding_Tutorials/Plague_Gun_(1.1)) - XML Def와 커스텀 C# 어셈블리까지 포함해 RimWorld 모딩 전반을 다루는 대표적인 종합 튜토리얼입니다. 실제로 동작하는 저장소 링크도 포함되어 있습니다. 무기 관련 변화가 1.1 이후 크게 달라지지 않아 1.3 기준으로도 여전히 참고 가치가 있습니다.

* (대부분 오래됨, 1.0 이후 업데이트 없음) [spdskatr's RimWorld Modding Resources](https://spdskatr.github.io/RWModdingResources/) - 그래도 유용한 자료 링크가 많이 남아 있습니다.
* (오래됨, 2017년 이후 업데이트 없음) [Roxxploxx's Modding Guide](https://github.com/roxxploxx/RimWorldModGuide/wiki)

### 고급 모딩 주제

* [Harmony 2 Documentation](https://harmony.pardeike.net/index.html) - Harmony는 RimWorld를 포함한 많은 Unity/C# 게임에서 모더들이 사용하는 라이브러리입니다. Reflection 기반으로 메서드 호출을 가로채거나(패치) 제한된 필드에 접근할 수 있게 해 주며, 고급 모드 제작에 자주 쓰입니다.
* (약간 오래됨) [Combat Extended Compatibility](https://steamcommunity.com/sharedfiles/filedetails/?id=1758482195) - 종족을 Combat Extended와 호환되게 만드는 방법을 설명하는 가이드입니다. 최신 CE 저장소 기준 정보는 [최신 참조 시트](https://github.com/CombatExtended-Continued/CombatExtended/wiki/Stat-&-Balance-Spreadsheets)도 함께 확인하는 것이 좋습니다.

