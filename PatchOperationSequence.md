# PatchOperationSequence 
일련의 패치 과정들을 순차적으로 실행합니다.  

아래의 예제를 보기전 **success**에 대해 설명하면 모든 패치명령은 해당 작업을 마치고 성공 실패여부를 반환합니다.  
만약 끝까지 마무리가 잘 되었다면 `True`를 반환하고 경로에 대상이 없거나 패치를 실패하면 `False`를 반환합니다.  

시퀀스는 그러한 성공정보를 가지고 패치명령 리스트에서 다음 패치를 적용할지 여부를 결정합니다.  
만약 중간에 false를 반환하는 명령이 있을 경우 해당 지점에서 중단하고 시퀀스 패치를 종료합니다.  

```xml
<Operation Class="PatchOperationSequence">
	<success>Always</success>
	<operations>
		<li Class="PatchOperationTest">
			<xpath>*/ThingDef[defName = "DiningChair"]/costList</xpath>
			<success>Invert</success>
		</li>
		<li Class="PatchOperationAdd">
			<xpath>*/ThingDef[defName = "DiningChair"]</xpath>
			<value>
				<costList>
					<Steel>15</Steel>
				</costList>
			</value>
		</li>
	</operations>
</Operation>
```
위 예제에서는 DiningChair의 고정 재료인 <costList>노드의 존재 유무를 확인 후 없다면 아래의 패치작업을 실행하는 명령입니다.  
먼저 PatchOperationSequence의 operations에는 2개의 명령이 존재합니다.  

**PatchOperationTest**와 **PatchOperationAdd**

`PatchOperationTest`에서 `xpath`(경로)상의 노드가 존재하는지 확인 후 존재하지 않는다면 `false`를 반환하게 됩니다.  
이때 `PatchOperationTest`의 `success`는 `Invert`값으로 실제 `DiningChair`정의에 `<costList>`노드가 존재하지 않으니  
`false`에 대한 `Invert`(반전)값인 `true`가 되고 따라서 아래의 `PatchOperationAdd`명령이 그대로 실행됩니다.  

물론 `PatchOperationAdd`명령만을 이용해 바로 추가하는 방법도 있지만  
위와 같이 하는 이유는 다른 모드에서 추가하거나 혹은 안정성을 위해 존재 유무를 한번 검사하고 추가를 함으로써  
오류로부터 안전해질 수 있기 때문입니다.  
