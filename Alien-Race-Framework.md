<p align="center">
<img src="https://steamuserimages-a.akamaihd.net/ugc/1824515621608894853/5AE15295349EE9518F044869E3E60F4D4521D3BB/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false" width="600" height="338">
</p>

***
# 이 문서는 Alien Race 모드의 AI 번역본입니다.

RimWorld에서 새로운 외계 종족을 만들기 위한 프레임워크
---


RimWorld의 종족 구성이 생각보다 그리 다양하지 않다고 느꼈고, 그걸 바꾸고 싶었다면 잘 찾아오셨습니다. 이 프레임워크를 사용하면 C# 지식이 없어도 XML만으로 새로운 인간형 종족을 손쉽게 추가할 수 있습니다.

### 기능 개요

* 피부색과 머리색을 가중치 기반으로 선택할 수 있는 커스텀 그래픽
* 생애 단계에 따라 변경되는 그래픽
* 꼬리나 귀 같은 다양한 신체 애드온 표시
* 시작 폰, 노예, 난민에 대한 통합 지원
* 성별 분포 설정
* 뒷이야기
* `drawSize` 지원(종족 크기와 별개로 설정 가능)
* 무성 종족 지원
* 노화 관련 신체 문제에 대한 선택적인 면역
* 선택적 강제 특성
* 인간형 종족을 먹거나 도축할 때의 반응까지 세부 설정할 수 있는 커스텀 생각
* 조정 가능한 관계 발생 확률
* 종족 제한 의류, 무기, 연구 프로젝트, 건물, 작업 청구서, 식물

더 자세한 내용이 궁금하다면, Humanoid Alien Races와 Biotech DLC의 기능 차이를 정리한 [[기능 비교|Feature-Comparison]] 문서도 참고해 주세요.

## 디스코드

RimWorld용 외계 종족 모드를 직접 만들고 싶거나, 관련 모드를 찾아보고 이야기하고 싶다면 언제든 [디스코드 서버](http://discord.gg/XMCRj46)에 참여해 주세요.

## 위키 변경 로그

<table>
<thead>
<tr><th align="left">날짜</th><th align="left">내용</th></tr>
</thead>
<tbody>
<tr><td>
<strong>2025-06-17</strong>
</td><td>
<ul>
<li>[[RimWorld 1.6 마이그레이션 가이드|RimWorld-1.6-Migration]] 문서가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2024-05-03</strong>
</td><td>
<ul>
<li>[[일반 설정|General-Settings]], [[신체 애드온|Body-Addons]], [[확장 그래픽|Extension-Graphics]], [[뒷이야기|Backstories]] 문서가 RimWorld 1.5의 신규 및 변경 구문에 맞춰 업데이트되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2024-03-14</strong>
</td><td>
<ul>
<li>RimWorld 1.5 불안정 브랜치에 대한 예비 지원이 포함된 Humanoid Alien Races의 새 개발 버전이 공개되었습니다. 자세한 내용은 [[RimWorld 1.5 마이그레이션 가이드|RimWorld-1.5-Migration]]를 참고해 주세요.</li>
</ul>
</td></tr>
<tr><td>
<strong>2024-01-29</strong>
</td><td>
<ul>
<li>Ideology 스타일링 스테이션 지원, 새로운 아동 및 연령 기반 커스터마이즈, 바닐라 능력 지원이 포함된 Humanoid Alien Races 새 버전이 출시되었습니다. [[전체 변경 사항|New-Features-2024-01-29]]을 확인해 주세요.</li>
</ul>
</td></tr>
<tr><td>
<strong>2024-01-20</strong>
</td><td>
<ul>
<li>[[개발 중인 기능|Features-In-Development]] 문서가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-08-24</strong>
</td><td>
<ul>
<li>[[일반 설정|General-Settings]]에 <code>raceGenes</code> 문서가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-05-29</strong>
</td><td>
<ul>
<li>기존에 문서화되지 않았던 <code>drawWithoutPart</code> 기능 설명이 [[신체 애드온|Body-Addons]]에 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-05-17</strong>
</td><td>
<ul>
<li>[[Royalty|Royalty-Compatibility]] 및 [[Ideology|Ideology-Compatibility]] DLC 호환성 통합 문서가 추가되었습니다.</li>
<li>[[종족 설정|Race-Settings]] 문서가 업데이트되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-04-29</strong>
</td><td>
<ul>
<li>[[생각 설정|Thought-Settings]], [[관계 설정|Relation-Settings]], [[호환성|Compatibility]], [[뒷이야기|Backstories]], [[PawnBios|PawnBioDef]] 문서를 정리하고 업데이트했습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-03-29</strong>
</td><td>
<ul>
<li>[[일반 설정|General-Settings]]에 여성 오프셋 및 크기 옵션 설명이 추가되었고, 기존에 문서화되지 않았던 <code>headOffsetSpecific</code> 옵션도 함께 정리되었습니다.</li>
<li>[[신체 애드온|Body-Addons]]의 여성 오프셋 관련 문서가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-01-29</strong>
</td><td>
<ul>
<li>[[일반 설정|General-Settings]]에 새로운 노년 머리카락 옵션이 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-01-26</strong>
</td><td>
<ul>
<li>[[일반 설정|General-Settings]]에 누락되어 있던 <code>offsetDefaults</code> 및 <code>anchorReplacements</code> 문서가 추가되었습니다.</li>
<li>가임 연령 곡선 예시에 빠져 있던 <code>points</code> 태그가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2023-01-03</strong>
</td><td>
<ul>
<li>[[종족 제한|Race-Restriction]]에서 <code>canGetPregnant</code>가 <code>canReproduce</code>로 변경되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2022-12-22</strong>
</td><td>
<ul>
<li>[[RimWorld 1.4 마이그레이션 가이드|RimWorld-1.4-Migration]]에 톡스 가스 저항 관련 참고 사항이 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2022-12-21</strong>
</td><td>
<ul>
<li>[[종족 제한|Race-Restriction]]에 제노타입 및 번식 제한 관련 문서가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2022-12-14</strong>
</td><td>
<ul>
<li>[[신체 애드온|Body-Addons]]에 <code>drawOnGround</code>, <code>drawForMale</code>, <code>drawForFemale</code>, <code>drawDrafted</code>, <code>drawUndrafted</code>, <code>jobs</code> 필드에 대한 누락된 문서가 추가되었습니다.</li>
</ul>
</td></tr>
<tr><td>
<strong>2022-12-13</strong>
</td><td>
<ul>
<li>[[RimWorld 1.4 마이그레이션 가이드|RimWorld-1.4-Migration]] 문서를 정리하고 재구성했습니다.</li>
<li>[[일반 설정|General-Settings]]에 Biotech의 번식 및 아동 호환성 설정이 추가되었습니다.</li>
</ul>
</td></tr>
</tbody>
</table>
