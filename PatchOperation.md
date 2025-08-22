# PatchOperation이란
패치 명령은 기존의 정의 파일들을 수정하는 작업입니다.  
간단하게는 코어의 정의 내용을 수정하는 것 부터 타인의 모드를 수정하거나 호환성 패치가 가능합니다.  

## 가능한 것들
* 바닐라 정의내용 수정
* 특정 모드 존재시 추가데이터 삽입 (호환성패치)
* 타인 모드의 정의내용 수정

# 패치명령 수행 순서
패치명령은 바로 적용되는 것이 아니라 모든 모드의 정의 파일을 읽은 후 적용을 해나갑니다. 

* Core  
* A  
* B  
* C  

위와 같이 모드가 배치되어있을때 아래의 순서로 수행됩니다.  

1. 코어 정의파일 로드
2. A, B, C순으로 정의 파일 로드
3. A모드 패치 실행
4. B모드 패치 실행
5. C모드 패치 실행
6. 모든 정의 내용 적용
  
### 패치 작업 간단 예시
바닐라에 아래와 같은 정의가 있다고 가정합시다.  
```xml
<ThingDef>
	<defName>Example</defName>
	<exampleNode>Some text</exampleNode>
	<exampleList/>
</ThingDef>
```
여러분의 모드인 B모드에서 exampleList태그 사이에 리스트 내용을 추가하고자 합니다.  
그러면 **PatchOperationAdd**를 통해 다음과 같이 추가할 수 있습니다.  
```xml
<Operation Class="PatchOperationAdd">
	<xpath>*/ExampleDef[defName="Example"]/exampleList</xpath>
	<value>
		<li>Something1</li>
		<li>Something2</li>
	</value>
</Operation>
```
### 결과
```xml
<ThingDef>
	<defName>Example</defName>
	<exampleNode>Some text</exampleNode>
	<exampleList>
		<li>Something1</li>
		<li>Something2</li>
	</exampleList>
</ThingDef>
```

