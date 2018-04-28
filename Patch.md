### 패치 함수
기존의 함수에 접근, 제어하는 하모니 함수들을 `패치 함수`라고 합니다.  
패치 함수들은 다음과 같은 `속성`이나 함수를 이용해 만들 수 있습니다.  
`[HarmonyTargetMethod]`, `[HarmonyPrepare]`, `[HarmonyPrefix]`, `[HarmonyPostfix]`, `[HarmonyTranspiler]`  

`TargetMethod()`, `Prepare()`, `Prefix()`, `Postfix()`, `Transpiler()`  

### TargetMethod
미확인
#### Prepare
미확인
#### Prefix
Prefix는 기존의 함수 이전에 먼저 실행됩니다.  
Prefix는 두가지 형태로 반환이 가능합니다. `void`와 `bool`  
bool로 반환할 경우 반환값에 따라 기존의 함수가 실행될지 여부를 결정하게 됩니다.  
true 일경우 기존의 함수를 실행하고 false일 경우 기존의 함수를 실행하지 않습니다. 
다음은 Prefix에 대한 예제입니다.

### Postfix 
Postfix는 기존의 함수 이후에 실행 됩니다.  
Postfix는 void 형태만 반환이 가능합니다.  

### Transpiler 
Transpiler는 C# 어셈블리어인 `IL`을 통해 기존의 코드를 교체하는 속성입니다.  
이것을 사용하면 기존 함수에서의 명령어 세트를 부분적 수정,교체,삭제가 가능합니다.  

### Patch 지침
Prefix와 Postfix 모두 원본함수에서 사용될 파라메터와 해당 클래스의 변수들에 접근할 수 있습니다.  
해당 파라메터와 패치할 클래스에 접근을 하기위해서는 아래와 같은 규칙들을 따라야 합니다.  

* 패치함수는 `static`형태의 함수여야 합니다.
* `Prefix`의 반환형은 `void` 또는 `bool` 만 가능합니다.
* `Postfix`는 `void`형태의 반환만 가능합니다.
* 패치할 클래스가 `static`형태가 아니라면 파라메터로 `__instance`라는 변수명을 사용하셔야 해당 인스턴스값에 액세스 할 수 있습니다. 구조체의 경우 값전달에서의 오버헤드를 피하기 위해 `ref`키워드를 통해 전달됩니다.
* 기존 함수의 반환값에 접근하기 위해서는 `__result`를 사용 하셔야 합니다.(prefix의 경우 해당 반환값의 기본값을 갖습니다. int일경우 0,float=0.0f)
* 패치 함수의 파라메터는 기존 함수의 파라메터들을 모두 선언할 필요 없습니다. (안해도 괜찮습니다.)
* 만약 기존 함수의 파라메터에 접근하기 위해서는 패치 함수에 파라메터명과 타입을 반드시 동일하게 해주셔야 합니다.
* 패치 함수는 파라메터를 가져올때 일반 혹은 `ref`형식을 이용할 수 있습니다.
Transpilers에는 2가지 선택적 매개 변수가 있습니다.
* `MethodBase`는 패치된 기존의 함수 그 자체입니다.   
* `IEnumerable<CodeInstruction>`는 기존 함수에서 실행되는 내부 어셈블리 명령어 집합입니다.

### 간단 예
```c#
//Customer클래스의 GetNames함수
private List<string> GetNames(int count, out Error error)

// prefix
// Customer클래스는 Static타입이 아닙니다. 따라서 Customer 인스턴스에 접근하려면 Customer __instance파라메터가 필요합니다.
// 만약 기존 함수에 int count파라메터가 변경되길 원한다면 ref를 추가하셔야 합니다.
// [이유는 C# 얕은 복사, 깊은 복사 그리고 Struct와 class형 파라메터가 작동방식이 서로 다르기 때문]
// 기존 함수가 실행되지 않기를 원한다면 bool타입으로 false를 반환
// 만약 false를 반환할 경우 List<string> __result를 통해 기존함수의 반환값 결정 가능
static bool Prefix(Customer __instance, List<string> __result, ref int count)

// postfix
// Error error
// - does not change any of those
static void Postfix(List<string> __result, Error error)

// transpiler
// - wants to use original method
static IEnumerable<CodeInstruction> Transpiler(MethodBase original, IEnumerable<CodeInstruction> instructions)
```
### 사용 예
다음 예제들을 통해 각각 패치 함수들이 어떤 방식으로 쓰이는지 알아볼 것 입니다.

예제에서 사용될 클래스는 `BiomeWorker_Desert`로 세계지도에서 사막 식생에 대한 정보를 결정합니다.  
여기서 `BiomeWorker`에서 상속받은 `GetScore`함수를 통해 각각의 바이옴들은 각 타일로부터 식생을 결정하게 됩니다.

이것을 `기존 함수 미실행, 해발고도 600이하 0이상, 강수량 300이하일 온도는 35도 이상일때만 생성`되도록 변경하고자 합니다.
각각의 패치 형태별로 예제를 보여드릴것 입니다.

#### 기존 함수

* `BiomeWorker_Desert`클래스는 Static 클래스가 아닙니다. 즉 각각의 인스턴스가 존재합니다. 만약 `BiomeWorker_Desert`의 멤버변수를 사용할 일이 있다면 `BiomeWorker __instance`혹은 `BiomeWorker_Desert __instance`라는 매개 변수가 필요합니다.[여기선 아닙니다.]  
* `GetScore`함수는 `Tile`타입의 파라메터를 가지고있고 그 이름은 `tile`입니다. 동일하게 작성해주어야 합니다.  
* `GetScore`함수의 반환형은 `float`타입 입니다. 반환값을 임의 지정하고자 한다면 `float __result`를 포함하셔야 합니다.  

```c#
//RimWorld.BiomeWorker_Desert 
public class BiomeWorker_Desert : BiomeWorker
{
    public override float GetScore(Tile tile)
    {
        if (tile.WaterCovered)//해발 고도 0이하면 -100점
        {
            return -100f;
        }
        if (tile.rainfall >= 600f)//강수량이 600이상이면 0점
        {
            return 0f;
        }
        return tile.temperature + 0.0001f; //온도+0.0001점을 반환
    }
}
```

#### Prifix
* 기존 클래스에서의 멤버변수를 사용할 필요가 없음으로 `__instance`파라메터는 제거
* `GetScore`의 반환되는 `float`타입의 점수로 바이옴이 책정됨으로 `__return`을 포함
* `Tile tile`의 멤버를 접근하여 조건검사를 해야함으로 포함
* 기존 함수가 미실행 되기 원함으로 bool타입의 함수로 작성후 return 값은 false

```c#
[HarmonyPatch(typeof(BiomeWorker_Desert))]
[HarmonyPatch("GetScore")]
[HarmonyPatch(new Type[] { typeof(Tile) })]
internal class DesertBiome_Patch
{
    static bool Prefix(float __return,Tile tile)
    {
        if ((tile.elevation>600)||(tile.elevation < 0))//해발고도 600초과 0미만
        {
            __return= - 100f;
            return false;
        }
        if (tile.temperature <35 )//강수량이 600이상이면 0점
        {
            __return= 0f;
            return false;
        }
        __return = tile.temperature + 0.0001f; //온도+0.0001점을 반환
        return false;//false임으로 기본 함수는 미실행됨.
    }
}
```
#### Postfix
* 기존 클래스에서의 멤버변수를 사용할 필요가 없음으로 `__instance`파라메터는 제거
* `GetScore`의 반환되는 `float`타입의 점수로 바이옴이 책정됨으로 `__return`을 포함
* `Tile tile`의 멤버를 접근하여 조건검사를 해야함으로 포함
* 기존 함수가 미실행 되기 원함으로 bool타입의 함수로 작성후 return 값은 false



























