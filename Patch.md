### 패치 함수
기존의 함수에 접근, 제어하는 하모니 함수들을 `패치 함수`라고 합니다.  
패치 함수들은 다음과 같은 `속성`이나 함수를 이용해 만들 수 있습니다.  
`[HarmonyTargetMethod]`  
`[HarmonyPrepare]`  
`[HarmonyPrefix]`  
`[HarmonyPostfix]`  
`[HarmonyTranspiler]`  

`TargetMethod()`  
`Prepare()`  
`Prefix()`  
`Postfix()`  
`Transpiler()`  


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