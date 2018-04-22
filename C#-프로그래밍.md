# C# 프로그래밍
이 챕터에서는 본격적인 C#프로그래밍을 해볼 것 입니다. 기능들을 만들고 새로운 아이템에 대한 클래스를 만들 것입니다.

### 1. 새 클래스 만들기
새 프로젝트를 만들면서 Class1.cs가 존재 하겠지만 상단에서 `프로젝트>새 항목추가`에서 `클래스`를 찾아 추가하실 수 있습니다.  
이제 새 클래스를 아래와 같이 만들어 줍니다.   
```c#
using RimWorld;
using Verse;

namespace Plague
{
    public class ThingDef_PlagueBullet : ThingDef
    {
        public float AddHediffChance = 0.05f; //The default chance of adding a hediff.
        public HediffDef HediffToAdd = HediffDefOf.Plague;
    }
}
```

