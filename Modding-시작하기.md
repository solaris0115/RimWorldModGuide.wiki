# Modding 시작하기
이 챕터에서는 모드를 만들기 위해 가장 기본적인 것을 다룹니다. 폴더 생성부터 모드 설정까지.

### 1. Mod 폴더 생성
우선 림월드의 기본 디렉토리로 이동합니다.(혹은 사용자 정의 디렉토리)  
`C:\Program Files (x86)\teamLibrary\steamapps\common\RimWorld`  

찾기 힘드시다면 다음 방법을 통해 찾으실 수 있습니다.  
`Steam > 라이브러리 > RimWorld 우클릭 > 속성 > 로컬 파일 > 로컬 폴더 컨텐츠 보기` 

찾으셨다면 Mods 폴더로 이동해 새로운 모드 이름을 하나 만듭니다.  
제목은 `PlugueGun`  

### 2. PlagueGun 폴더에 About 폴더를 생성
생성하시면 다음과 같은 구조를 갖게 됩니다.  
![](https://github.com/jhjjgu0115/RimWorldModGuide/blob/master/Image/About.png?raw=true)  
_폴더명이 testmod인건 신경쓰지 맙시다._

### 3. About 폴더에 새 텍스트 파일을 만들고 About.xml로 이름을 변경해줍니다.  
NotePad++에서 xml 형식으로 저장하거나 .txt파일을 만든뒤 확장자를 .xml로 변경하셔도 됩니다.  
About.xml은 RimWorld 게임내 모드 목록에서 정보를 표시해줍니다.  
만들었다면 수정을 합니다.
```xml
    <?xml version="1.0" encoding="utf-8"?>
    <ModMetaData>
        <name>모드 제목</name>
        <author>당신의 이름</author>
        <targetVersion>0.18.0</targetVersion>
        <description>
             여기엔 당신의 모드 설명
        </description>
    </ModMetaData>
```
위와 같이 적고 저장합니다.  
`targetVersion`에는 당신의 모드가 적용될 림월드의 버전을 적어주시면 됩니다. 현재 모드는 0.18버전입니다.


### 4. 미리보기 이미지
About 폴더에 적당히 이쁜 Preview.png 혹은 jpeg 형식의 파일을 저장합니다.
480X300 Pixel 크기를 추천하지만 사실 해상도는 큰 의미가 없습니다.


### 5. 정의 폴더 생성
About 폴더를 나와 PlagueGun 폴더에 Defs 폴더를 만들어 줍니다.  
> ###### **여기서 Defs**란?  
> Defs는 게임내 각종 개체들에 대해 정의를 해줍니다. C#에서 정의된 개념으로부터 각종 총이나 무기, 장비, 건축물, 상태이상, 동물등 존재하는 모든것을 정의내려주고 그 값을 정해줍니다.  
> 예를 들어 신규 레일건을 만든다면 그 레일건의 데미지, 가격, 연사속도, 사거리,재료,이미지,사운드등 모든 요소들을 정의를 내려야 합니다.  

Defs 폴더 안에 ThingsDefs 폴더도 만들어 줍니다. 만들고나면 아래와 같은 구조가 되었을 겁니다.  
`RimWorld> Mods> PlagueGun> Defs> ThingDefs`  

### 6. 정의하기
이제 ThingDefs 폴더에 RangedWeapon_PlagueGun.xml 파일을 만듭니다.  
이 파일에서는 두가지 정의를 할것입니다. `역병총과 역병탄환`  

우선 맨위 XML문서임을 알리는 코드를 적습니다.  
```xml
    <?xml version="1.0" encoding="utf-8"?>
```
그리고 앞으로 적힐 데이터가 `정의` 임을 알리는 코드를 달아줍니다.  
```xml
    <?xml version="1.0" encoding="utf-8"?>
    <Defs>
    </Defs>
```
이제 총에 대해 정의할 것인데 무엇이 있는지를 모릅니다. 하지만 우린 게임내 존재하는 총들이 무엇이 존재하는지 알고 있습니다.
다음 위치로 이동합니다.  

`RimWorld\Mods\Core\Defs\ThingDefs_Misc`

해당 위치에는 다양한 개체에 대한 정의가 존재합니다. 그중 우리가 필요한 총에 대한 정의는 Weapons_Guns.xml 입니다.
아래와 리볼버에 대한 내용을 찾습니다. (검색어 revolver)

```xml
    <!--==========================총==========================-->
    <ThingDef ParentName="BaseHumanMakeableGun">
        <defName>Gun_Revolver</defName>
        <label>revolver</label>
        <description>Ancient pattern double-action revolver. Somewhat weak, medium range, quick.</description>
        <graphicData>
            <texPath>Things/Item/Equipment/WeaponRanged/Revolver</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <soundInteract>InteractRevolver</soundInteract>
        <statBases>
            <WorkToMake>15000</WorkToMake>
            <Mass>1.4</Mass>
            <AccuracyTouch>0.91</AccuracyTouch>
            <AccuracyShort>0.71</AccuracyShort>
            <AccuracyMedium>0.50</AccuracyMedium>
            <AccuracyLong>0.32</AccuracyLong>
            <RangedWeapon_Cooldown>1.38</RangedWeapon_Cooldown>
            <Weapon_Bulk>0.5</Weapon_Bulk>
        </statBases>
        <weaponTags>
            <li>SimpleGun</li>
        </weaponTags>
        <costList>
            <Steel>30</Steel>
            <Component>2</Component>
        </costList>
        <verbs>
            <li>
                <verbClass>Verb_Shoot</verbClass>
                <hasStandardCommand>true</hasStandardCommand>
                <defaultProjectile>Bullet_Revolver</defaultProjectile>
                <warmupTime>0.3</warmupTime>
                <range>26</range>
                <soundCast>ShotRevolver</soundCast>
                <soundCastTail>GunTail_Light</soundCastTail>
                <muzzleFlashScale>9</muzzleFlashScale>
            </li>
        </verbs>
        <tools>
            <li>
                <label>grip</label>
                <capacities>
                    <li>Blunt</li>
                </capacities>
                <power>8</power>
                <cooldownTime>1.6</cooldownTime>
            </li>
            <li>
                <label>barrel</label>
                <capacities>
                    <li>Blunt</li>
                    <li>Poke</li>
                </capacities>
                <power>8</power>
                <cooldownTime>1.6</cooldownTime>
            </li>
        </tools>
    </ThingDef>
    <!--==========================총알==========================-->
    <ThingDef ParentName="BaseBullet">
        <defName>Bullet_Revolver</defName>
        <label>revolver bullet</label>
        <graphicData>
            <texPath>Things/Projectile/Bullet_Small</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <projectile>
            <flyOverhead>false</flyOverhead>
            <damageDef>Bullet</damageDef>
            <damageAmountBase>11</damageAmountBase>
            <speed>55</speed>
        </projectile>
    </ThingDef>
```
찾으셨다면 위 `<Defs>`사이에 넣어줍니다. 넣으셨다면 아래와 같이 되었을 것입니다.  
```xml
    <?xml version="1.0" encoding="utf-8"?>
    <Defs>
        <!--==========================총==========================-->
        <ThingDef ParentName="BaseHumanMakeableGun">
           ...
        </ThingDef>
        <!--==========================총알==========================-->
        <ThingDef ParentName="BaseBullet">
           ...
        </ThingDef>
    </Defs>
```
이제 역병총과 역병탄을 정의 내려봅시다.  
이름,가격,데미지,정확도,사거리,재료 등등..

```xml
    <!--==========================총==========================-->
    <ThingDef ParentName="BaseHumanMakeableGun">
        <defName>PlagueGun</defName>
        <label>plagueGun</label>
        <description>When you Hit, Di-Jim. Go Jim go</description>
           ...
    </ThingDef>
```

마찬가지로 총알도 작업을 해줍니다.  

```xml
    <!--==========================총알==========================-->
    <ThingDef ParentName="BaseBullet">
        <defName>PlaugeGun_Bullet</defName>
        <label>plagueGun bullet</label>
        <graphicData>
            <texPath>Things/Projectile/Bullet_Small</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
             ...
    </ThingDef>
```
좋습니다. 이제 당신의 커스텀 역병총과 역병탄이 만들어졌습니다.  
하지만 이것은 이름과 숫자가 조금 바뀐 **일반 총** 일뿐 아직은 특별한 기능을 갖고 있지 않습니다.

다음 문서에서 이 커스텀 총에 특별한 기능을 부여할 것 입니다.  
  
  
  
다음: [XML과 C# 연결하기](https://github.com/jhjjgu0115/RimWorldModGuide/wiki/XML%EA%B3%BC-C%23-%EC%97%B0%EA%B2%B0%ED%95%98%EA%B8%B0)