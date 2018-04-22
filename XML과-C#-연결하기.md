# XML과 C# 연결하기
이 챕터에서는 만들어 둔 아이템과 C#에서 만든 기능들을 연결하는 것에 대해 다룹니다.  


XML이 아이템에 대한 정보를 다룬다면 C#에서는 기능과 그 원형에 대해서 다루게 됩니다.  
이 두가지를 연결을 시켜야 각각의 특별한 아이템들은 제 기능을 할 수 있습니다.

### 1. 사용자 지정 클래스 연결하기
기존의 탄환은 피해와 확률적으로 총상을 입힙니다.  
우리가 만들 것은 역병을 확률적으로 부여하는 총알입니다.  
따라서 역병에 관한 코딩을 하고 XML파일에 이것을 연결하는 작업을 할 것입니다.  

아래는 바로 이전문서에서 작업한 역병탄환 입니다.  
```xml
    <ThingDef ParentName="BaseBullet">
        <defName>PlaugeGun_Bullet</defName>
```
이제 이 역병총알에 코딩할 역병총알 클래스를 연결해줍니다.  
```xml
    <ThingDef Class="Plague.ThingDef_PlagueBullet" ParentName="BaseBullet">
        <defName>PlaugeGun_Bullet</defName>
```
클래스 이름이나 Namespace와 같이 작명에 대한 여러가지 규칙이 있지만 이는 다른 문서에서 다루도록 하겠습니다.  
위와 같이 작성을 마치셨다면 아래와 같이 코드 몇 줄을 더 추가해줍니다.  
```xml
    <projectile>
      <damageDef>Bullet</damageDef>
      <damageAmountBase>5</damageAmountBase>
      <speed>80</speed>
    </projectile>
        <!--           여기부터              -->
	<AddHediffChance>0.95</AddHediffChance>
	<HediffToAdd>Plague</HediffToAdd>
	<thingClass>Plague.Projectile_PlagueBullet</thingClass>
        <!--           여기까지              -->
    </thingDef>
```
방금 추가된 코드는 역병을 부여할 확률과 부여할 상태이상을 정하는것 입니다.  
95%확률로 역병을 부여하게 됩니다.  

다음: [C# 프로그래밍 환경 만들기](https://github.com/jhjjgu0115/RimWorldModGuide/wiki/C%23-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%ED%99%98%EA%B2%BD-%EB%A7%8C%EB%93%A4%EA%B8%B0)



