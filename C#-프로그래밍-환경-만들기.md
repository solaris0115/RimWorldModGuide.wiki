# C# 프로그래밍 환경 만들기
이 챕터에서는 C# 프로그래밍 기초를 다룹니다. 환경을 설정하고 새로운 기능들을 만들어 볼것 입니다.

### 1. 새 프로젝트 만들기
우선 프로그래밍 환경을 준비해야합니다.  
비주얼 스튜디오를 실행한 뒤 새 프로젝트를 만들어 줍니다.   

<img src="https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/%EC%83%88%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8.png">

<img src="https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/%EB%8B%B7%EB%84%B7%20%ED%94%84%EB%A0%88%EC%9E%84%20%EC%9B%8C%ED%81%AC.png?raw=true">

위와 같이 선택을 한 뒤 프로젝트 제목은 `PlagueGun`으로 지어줍니다.  
저장할 위치는 아래와 같습니다.  
`RimWorld\Mods\PlagueGun\Source`  

### 2. 프로젝트 설정
다음은 프로젝트의 속성을 설정합니다.  

<img src="https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%86%8D%EC%84%B1.png?raw=true">  
<img src="https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/%EB%8C%80%EC%83%81%20%ED%94%84%EB%A0%88%EC%9E%84%20%EC%9B%8C%ED%81%AC.png?raw=true">  

응용 프로그램에서 어셈블리와 네임스페이스를 XML에서 선언해둔 이름과 일치시켜줍니다.  
이전 챕터에서 `<ThingDef Class="Plague.ThingDef_PlagueBullet" ParentName="BaseBullet">`과 같이 작성했을 것입니다.  
저기서 Namespace는 `Class="Plague.ThingDef_....`에서 **Plague**입니다.
그리고 대상 프레임 워크는 3.5로 변경해줍니다.  
이 부분은 림월드 더 높은 버전의 유니티로 만든다면 더 높은 버전의 프레임 워크를 지원할 것입니다.

이제 빌드 탭에 가서 어셈블리 파일(*.dll)이 출력될 경로를 설정해줍니다.  
`RimWorld\Mods\PlagueGun\Assemblies`  
그리고 오른쪽 아래 고급탭을 열어 아래와 같이 설정합니다.  
<img src="https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/%EC%BB%B4%ED%8C%8C%EC%9D%BC.png?raw=true">


<img src="">
<img src="">
<img src="">
<img src="">




















<img src="">

