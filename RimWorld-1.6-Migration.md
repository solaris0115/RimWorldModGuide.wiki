이 문서는 RimWorld 1.6 및 예정된 Odyssey DLC에 대응하기 위한, Humanoid Alien Races용 바닐라 변경점과 호환성 업데이트 가이드입니다. 아직 작업 중인 문서이며 새로운 정보가 확인될 때마다 갱신됩니다. 최신 정보는 **[Alien Races 디스코드](http://discord.gg/XMCRj46)**에서 확인해 주세요.

이 문서는 주로 Humanoid Alien Races와 직접 관련된 게임 변경점을 다룹니다. 보다 넓은 범위의 게임 변경 기록과 공식 변경 로그, 모더 프라이머 링크가 필요하다면 메인 RimWorld Wiki의 [RimWorld 1.6 Mod Updates](https://rimworldwiki.com/wiki/Modding_Tutorials/RimWorld_1.6_Mod_Updates) 문서도 함께 참고하세요.

현재 개발 버전의 Humanoid Alien Races는 GitHub의 Dev 브랜치를 내려받거나, Steam Workshop의 **[Humanoid Alien Races - Dev](https://steamcommunity.com/sharedfiles/filedetails/?id=2640710953)**를 통해 사용할 수 있습니다. 이 버전은 라이브 HAR과 다른 `packageId`를 사용하므로, 모드들이 누락된 의존성 오류를 띄울 수 있습니다. 이는 정상이며 무시해도 됩니다. 단, 둘을 동시에 로드하면 게임이 망가집니다.

# RimWorld 1.6 핵심 변경점

전반적으로 RimWorld v1.6은 Humanoid Alien Races에 큰 영향을 주지 않은 것으로 보입니다. 추가로 수정이 필요한 변경점을 발견했다면, 이 문서를 갱신할 수 있도록 디스코드에 알려 주세요.

* `<forceGender>`가 이제 `RaceProperties`의 필드가 되었습니다. 이제 종족 전체를 한 성별로만 생성되게 강제할 수 있으며, 예전처럼 모든 `PawnKindDef`에 `<fixedGender>`를 넣지 않아도 됩니다.
* `ScenarioDef`에는 시작할 행성 레이어를 정의하는 새 필드가 여러 개 추가되었습니다. 이를 생략하면 시나리오가 제대로 로드되지 않을 수 있습니다. 커스텀 시나리오를 사용한다면 새 추상 클래스인 `ScenarioBase`를 상속하는 것을 고려해 보세요.

# Odyssey DLC 호환성

작성 시점인 2025-06-17 기준, 아래 내용은 데이터 마이닝만으로 파악된 것이므로 최종 DLC 내용과 다를 수 있으며, 전체를 다 반영하지 못했을 수도 있습니다.

## StatDef

다른 DLC 전용 `StatDef`와 마찬가지로, Odyssey를 의존성으로 강제하지 않은 상태에서 이 값을 사용할 경우 `MayRequire="Ludeon.RimWorld.Odyssey"`를 붙여야 합니다.

* `VacuumResistance` - 폰이 진공 화상 피해를 받는지 여부를 결정하는 것으로 보입니다. 아마 우주나 공기가 없는 환경에서 사용될 가능성이 큽니다. 기본값은 `0`이며, `1.0`이면 완전 면역이 됩니다. 다만 정찰 갑옷이나 해병 갑옷처럼 `VacuumResistance`가 붙은 바닐라 의류도 완전 면역은 아니므로, 폰이 진공 상태에 무기한 머물 수 있는 것은 아닙니다.
* `PilotingAbility`
* `FishingSpeed`
* `FishingYield`
* `GravshipRange` - 아마 폰 전용 스탯은 아닐 가능성이 큽니다.
* `SubstructureSupport` - 이것도 아마 폰 전용 스탯은 아닐 가능성이 큽니다.

## FactionDef

* 새 `<arrivalLayerWhitelist>` 항목이 추가되었습니다. 현재로서는 바닐라 `Mechanoids` 세력에만 있는 것으로 보이며, 바닐라 `Surface` 레이어와 Odyssey의 `Orbit` 레이어를 `MayRequire`와 함께 명시적으로 나열합니다. 이는 어떤 세력이 어떤 행성 레이어를 습격할 수 있는지 제한하는 역할일 가능성이 있습니다.
