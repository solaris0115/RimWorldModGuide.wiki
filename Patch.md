### 패치 함수
기존의 함수에 접근, 제어하는 하모니 함수들을 `패치 함수`라고 합니다.  
패치 함수들은 다음과 같은 `속성`이나 함수를 이용해 만들 수 있습니다.  
`[HarmonyTargetMethod]`, `[HarmonyPrepare]`, `[HarmonyPrefix]`, `[HarmonyPostfix]`, `[HarmonyTranspiler]`  

`TargetMethod()`, `Prepare()`, `Prefix()`, `Postfix()`, `Transpiler()`  

#### TargetMethod
미확인
#### Prepare
미확인
#### Prefix
Prefix는 기존의 함수 이전에 먼저 실행됩니다.  
Prefix는 두가지 형태로 반환이 가능합니다. `void`와 `bool`  
bool로 반환할 경우 반환값에 따라 기존의 함수가 실행될지 여부를 결정하게 됩니다.  
true 일경우 기존의 함수를 실행하고 false일 경우 기존의 함수를 실행하지 않습니다. 
다음은 Prefix에 대한 예제입니다.

#### Postfix 
Postfix는 기존의 함수 이후에 실행 됩니다.  
Postfix는 void 형태만 반환이 가능합니다.  

#### Transpiler 
Transpiler는 C# 어셈블리어인 `IL`을 통해 기존의 코드를 교체하는 속성입니다.  
이것을 사용하면 기존 함수에서의 명령어 세트를 부분적 수정,교체,삭제가 가능합니다.  

#### Patch 지침
Prefix와 Postfix 모두 원본함수에서 사용될 파라메터와 해당 클래스의 변수들에 접근할 수 있습니다.  
해당 파라메터와 패치할 클래스에 접근을 하기위해서는 아래와 같은 규칙들을 따라야 합니다.  

* 패치함수는 `static`형태의 함수여야 합니다.
* `Prefix`의 반환형은 `void` 또는 `bool` 만 가능합니다.
* `Postfix`는 `void`형태의 반환만 가능합니다.
* 패치할 클래스가 `static`형태가 아니라면 파라메터로 `__instance`라는 변수명을 사용하셔야 해당 인스턴스값에 액세스 할 수 있습니다. 구조체의 경우 값전달에서의 오버헤드를 피하기 위해 `ref`키워드를 통해 전달됩니다.
* 기존 함수의 반환값에 접근하기 위해서는 `__result`를 사용 하셔야 합니다.(prefix의 경우 해당 반환값의 기본값을 갖습니다. int일경우 0,float=0.0f)
* 















