
# Example

## 1. Basic SerializableEvent

Write a script as follow, and add it to gameObject.

```csharp

public class SerializableEventExample : MonoBehaviour
{
    static  SerializableEventExample(){
        //EnsureCall is required both in Editor&Runtime
        CachedCallArguementsTypeRegister.EnsureCall<string,Rect>();
        CachedCallArguementsTypeRegister.EnsureCall<Transform,Vector2,bool>();
    }

    public SerializableEvent myEvent;

    public void RunVoid(){}

    public void RunInt(int number){}

    public void RunStringRect(string name,Rect rect){}

    public void RunObjectVector2Bool(Transform target,Vector2 position,bool immediately){}
}


```

Editor inspector will display like :

![](.images/img1.jpeg)

Then, add different callbacks:

![](.images/img2.jpeg)