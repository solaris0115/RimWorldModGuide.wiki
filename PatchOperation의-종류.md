# XML 데이터
XML에는 기본적으로 노드, 애트리뷰트가 있으며 림월드의 정의데이터 또한 XML을 바탕으로 두기에 각각의 두가지에 대한 패치작업이 있습니다. 그리고 추가적으로 복잡한 패치 작업을 위한 명령들이 존재합니다.  

```xml
<ThingDef Name="BaseBullet" Abstract="True">
	<category>Projectile</category>
	<tickerType>Normal</tickerType>
	<altitudeLayer>Projectile</altitudeLayer>
	<thingClass>Bullet</thingClass>
	<label>bullet</label>
	<useHitPoints>False</useHitPoints>
	<neverMultiSelect>True</neverMultiSelect>
	<graphicData>
		<shaderType>Transparent</shaderType>
	</graphicData>
</ThingDef>
```
ThingDef, category, tickerType, altitudeLayer, thingClass과 같이 <노드명>을 포함하는 것이 XML 노드라고 말합니다.  
Name, Abstract과 같이 각 노드의 태그내에 적힌 요소를 애트리뷰트라고 합니다.  
True, Projectile, Normal, Bullet, 0.4, (1,5)처럼 노드사이, 애트리뷰트에 존재하는 이것을 값이라고 합니다.  

각각의 값들은 실제 코드상에서 존재하는 노드의 데이터형에 맞춰야 하며 이것이 맞지 않을경우 게임을 로드했을때 에러를 출력하게 됩니다.  
만약 BaseBullet과 같이 모든 투사체의 기본이 되는 데이터가 오류를 일으키면 이후 모든 투사체 데이터들이 생성되지 않습니다.  

이는 다소 복잡한 부분이니 패치 명령부분에서는 다루지 않도록 하겠습니다.


#패치 명령 종류

다음은 각 대분류를 적용 대상으로 합니다.

* XML 노드
  * PatchOperationAdd
  * PatchOperationInsert
  * PatchOperationRemove 
  * PatchOperationReplace


어떤것들이 가능한가.
1. 바닐라 모드 수정
2. 다른 모드와의 호환성추가
3. 타인의 모드 정의 수정
4. 특정 모드 존재시 내 모드 수정


예를 들면 글루미 가구모드는 기본적으로 바닐라 레시피만 제작이 가능합니다.  
만약 베지타블 가든모드를 위해 XML 정의를 수정하면 베지타블 가든모드가 없을때 사용할 수 없음으로 정의 내용이 특정모드의 존재유무에 따라 유동적으로 변경되도록 해야합니다. 이때 우리는 patch를 사용합니다.  
  
VGP의 레서피를 이용하기 위해서는 기본적으로 무엇을 추가해야할 지 알아야한다.
VGP에서 기본 조리대에 레서피가 추가된다.
