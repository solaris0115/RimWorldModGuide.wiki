# Harmony

### Harmony 라이브러리란?
**Harmony**(이하 하모니)는 런타임 중 `.Net` 메서드를 접근, 제어 하기 위한 라이브러리입니다.  
하모니는 다음과 같은 기능들을 제공합니다.  

* 기존의 코드를 유지
* 당신의 새로운 코드를 기존 코드 전,후에 실행.
* 기존의 코드 수정[IL]
* 하나의 개체에 하모니를 통한 복수의 접근, 제어시 충돌 방지.

### 사용 최소 조건
하모니는 `.Net 2.0`이상부터 작동 가능하도록 설계되어 있습니다. 림월드에 쓰인 Unity 버전은 `.Net 3.5'를 지원함으로 큰 문제가 없을 것입니다. 그외 다른 의존성은 없으며 비슷한 타게임의 개발 환경에서도 작동할 가능성이 있습니다.  
하모니는 기본적으로 PC, Mac, Linux에서 테스트 되었으며 32/64 bit 모두 지원합니다.  
일반적 Unity 개발 환경에서는 단순히 하모니 dll을 포함하시기만 하면 됩니다.  
  
모든 버전에서 `.Net Core`에 대한 지원을 할 예정이며 현재 테스트 중 입니다.  
프로젝트 내에 하모니dll을 추가하고 이후 `ILMerge`와 같은 도구로 어셈블리 출력물에 합치세요.  
하모니 라이브러리의 이름은 `0Harmony.dll`입니다.  


### 간단한 예
다음은 구체적인 예 입니다. 하모니는 모든 응용프로그램 및 코드와 함께 작동 가능합니다.  

다음은 곤충 군락이 생성하는 곤충들에 대한 예제입니다.  
곤충 군락에서 생성되는 개체들은 XML로 정의되어 있지 않고 코드를 통해 추가되어 있습니다.  
따라서 곤충 군락에서 메가스파이더만 생성되지 않게 하기 위해서 아래와 같은 방법을 통해 변경할 수 있습니다.  

#### 오리지널 코드
```c#
//RimWorld.Hive Original Code
private bool TrySpawnPawn(out Pawn pawn)
{
	if (!this.canSpawnPawns)
	{
		pawn = null;
		return false;
	}
	List<PawnKindDef> list = new List<PawnKindDef>();
	list.Add(PawnKindDefOf.Megascarab);//메가스캐럽
	list.Add(PawnKindDefOf.Spelopede);//스펠로피드
	list.Add(PawnKindDefOf.Megaspider);//메가스파이더
        //를 스폰리스트에 추가.
        ...
}
```

#### 하모니(Prefix)를 통해 교체한 코드
`Prefix`를 통해 기존의 Hive 코드가 실행되기 전 아래의 코드가 실행되고 
```c#
using System;
using Verse;
using Harmony;
using System.Reflection;

namespace HarmonyTest
{
	[StaticConstructorOnStartup]
	class Main
	{
		static Main()
		{
			var harmony = HarmonyInstance.Create("com.github.harmony.rimworld.mod.example");
			harmony.PatchAll(Assembly.GetExecutingAssembly());
		}
	}

	[HarmonyPatch(typeof(Hive))]
	[HarmonyPatch("TrySpawnPawn")]
	[HarmonyPatch(new Type[] { typeof(Pawn) })]
	class Patch
	{
		static bool Prefix(Out Pawn pawn)
		{
			if (!this.canSpawnPawns)
        		{
				pawn = null;
				return false;
			}
			List<PawnKindDef> list = new List<PawnKindDef>();
			list.Add(PawnKindDefOf.Megascarab);//메가스캐럽
			list.Add(PawnKindDefOf.Spelopede);//스펠로피드
			//메가스파이더만 삭제.
			//를 스폰리스트에 추가.

			...

			return false;
		}
	}
}
```



