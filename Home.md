# 림월드 Modding 가이드
**이 가이드는 림월드 모드 제작자들을 위해 만들었습니다.** 웹상에는 다양한 가이드가 존재하지만 산발적이고 언어적,기술적 문제에 쉽게 직면할 수 있습니다. 이 가이드는 기술적 문제를 단계별로 다루어 모드를 제작하는데 도움이 될 수 있도록 작성했습니다.

***

* ### 시작하기 앞서 필요한 것
  * [림월드](https://rimworldgame.com/)
  * [NotePad++](https://notepad-plus-plus.org/)
  * [비주얼 스튜디오](https://www.visualstudio.com/ko/vs/community/?rr=https%3A%2F%2Fludeon.com%2Fforums%2Findex.php%3Ftopic%3D33219.msg338626)
  * [ILSPY ](https://github.com/icsharpcode/ILSpy/releases) or [dnSpy](https://github.com/0xd4d/dnSpy/releases)    


### Modding 시작하기
#### 1. Mod 폴더 생성
우선 림월드의 기본 디렉토리로 이동합니다.(혹은 사용자 정의 디렉토리)  
`C:\Program Files (x86)\SteamLibrary\steamapps\common\RimWorld`  

찾기 힘드시다면 다음 방법을 통해 찾으실 수 있습니다.  
`Steam > 라이브러리 > RimWorld 우클릭 > 속성 > 로컬 파일 > 로컬 폴더 컨텐츠 보기` 

찾으셨다면 Mods 폴더로 이동해 새로운 모드 이름을 하나 만듭니다.  
제목은 `PlugueGun`  

#### 2. PlagueGun 폴더에 About 폴더를 생성
생성하시면 다음과 같은 구조를 갖게 됩니다.  
![](https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/About.png?raw=true)  
#### 3. About 폴더에 새 텍스트 파일을 만들고 About.xml로 이름을 변경해줍니다.  
NotePad++에서 xml 형식으로 저장하거나 .txt파일을 만든뒤 확장자를 .xml로 변경하셔도 됩니다.  
About.xml은 RimWorld 게임내 모드 목록에서 정보를 표시해줍니다.  
만들었다면 수정을 합니다.

    <?xml version="1.0" encoding="utf-8"?>
    <ModMetaData>
        <name>모드 제목</name>
        <author>당신의 이름</author>
        <targetVersion>0.18.0</targetVersion>
        <description>
             테스트용 역병 총
        </description>
    </ModMetaData>

위와 같이 적고 저장합니다.


#### 4. 미리보기 이미지
About 폴더에 적당히 이쁜 Preview.png 혹은 jpeg 형식의 파일을 저장합니다.
480X300 Pixel 크기를 추천하지만 사실 해상도는 큰 의미가 없습니다.


#### 5. 정의 폴더 생성
About 폴더를 나와 PlagueGun 폴더에 Defs 폴더를 만들어 줍니다.
> ###### **여기서 Defs**란?  
> Defs는 게임내 각종 개체들에 대해 정의를 해줍니다. C#에서 정의된 개념으로부터 각종 총이나 무기, 장비, 건축물, 상태이상, 동물등 존재하는 모든것을 정의내려주고 그 값을 정해줍니다.  
> 예를 들어 신규 레일건을 만든다면 그 레일건의 데미지, 가격, 연사속도, 사거리,재료,이미지,사운드등 모든 요소들을 정의를 내려야 합니다.

