 ### 하모니 인스턴스화
하모니는 dll만 포함시킨다고 작동되지 않습니다. 현재의 모드가 하모니를 인스턴스화 시켜야 합니다.  
그러기 위해서 `HarmonyInstance.Create("도메인")`를 이용해야 합니다.  
`"도메인"`에는 해당 모드의 고유 ID가 들어가야하며 이는 역 도메인 표기법을 따릅니다.  
ID는 다른 창작자가 당신이 만든 모드에 접근, 제어할 수 있게 해주며 자세한 내용은 [Patch](https://github.com/jhjjgu0115/RimWorldModGuide/wiki/Patch) 항목을 참고하시기 바랍니다.  

다음은 인스턴스화의 예제 입니다.  
```c#
HarmonyInstance harmonyInstance = HarmonyInstance.Create("com.solaris.rimworld.mod");
```
이제 하모니 인스턴스가 있으니 패치 코드를 자동으로 찾아 적용할 수 있습니다.  
```c#
harmonyInstance.PatchAll(Assembly.GetExecutingAssembly());
```

인스턴스화 전체 코드
```c#
using Harmony;
using System.Reflection;
using Verse;
using System;

namespace Solaris
{
    [StaticConstructorOnStartup]
    internal static class Solaris
    {
        static readonly Type patchType = typeof(Solaris);

        static Solaris()
        {
            HarmonyInstance harmonyInstance = HarmonyInstance.Create("com.solaris.rimworld.mod");
            harmonyInstance.PatchAll(Assembly.GetExecutingAssembly());
        }
    }
```

### 수동 적용
다음과 같은 방법으로 사용자 임의 패치 코드를 수동 적용할 수 있습니다.  
```c#
var harmonyInstance = HarmonyInstance.Create("com.company.project.product");
var original = typeof(기존클래스).GetMethod("접근제어할 함수");
var prefix = typeof(내가만든클래스1).GetMethod("어썸한_함수");
var postfix = typeof(내가만든클래스2).GetMethod("데미지주는_함수");
harmonyInstance .Patch(original, new HarmonyMethod(prefix), new HarmonyMethod(postfix));
```

### 기존 패치 확인
타 모드에서의 패치된 함수 목록을 얻으려면 다음과 같이 해야 합니다.
```c#
HarmonyInstance harmonyInstance= HarmonyInstance.Create("com.company.project.product"); 
List<MethodInfo> methodList = harmonyInstance.GetPatchedMethods();
foreach ( MethodInfo method in methodList )
{
	//...
}
```
혹은 특정 함수에 대한 패치를 확인하기 위해서 다음과 같이 할 수있습니다.  
```c#
HarmonyInstance harmonyInstance = HarmonyInstance.Create("com.company.project.product"); 
MethodInfo originalMethod = typeof(TheClass).GetMethod("TheMethod");
Patches info = harmonyInstance.IsPatched(originalMethod);
if (info == null) return; // not patched
foreach (Patch patch in info.Prefixes)
{
	Console.WriteLine("index: " + patch.index);
	Console.WriteLine("index: " + patch.owner);
	Console.WriteLine("index: " + patch.patch);
	Console.WriteLine("index: " + patch.priority);
	Console.WriteLine("index: " + patch.before);
	Console.WriteLine("index: " + patch.after);
}
foreach (var patch in info.Postfixes)
{
	//...
}
foreach (var patch in info.Transpilers)
{
	//...
}
// all owners shortcut
Console.WriteLine("all owners: " + info.Owners);
```

다음: [Patch](https://github.com/jhjjgu0115/RimWorldModGuide/wiki/Patch)
