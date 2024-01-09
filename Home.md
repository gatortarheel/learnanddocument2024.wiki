2024-01-29

C# 12 Primary Constructors
- reddit seems to think it's not quite done
https://www.reddit.com/r/dotnet/comments/17vrlk4/is_there_anyone_else_who_thinks_that_c12_primary/


https://github.com/dotnet/docs/blob/main/docs/csharp/whats-new/tutorials/primary-constructors.md

You can add parameters to a struct or class declaration to create a primary constructor. Primary constructor parameters are in scope throughout the class definition. It's important to view primary constructor parameters as parameters even though they are in scope throughout the class definition. Several rules clarify that they're parameters:

    Primary constructor parameters may not be stored if they aren't needed.
    Primary constructor parameters aren't members of the class. For example, a primary constructor parameter named param can't be accessed as this.param.
    Primary constructor parameters can be assigned to.
    Primary constructor parameters don't become properties, except in [record](https://github.com/dotnet/docs/blob/main/docs/csharp/language-reference/builtin-types/record.md) types.


https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/primary-constructors

```C# Example
public readonly struct Distance(double dx, double dy)
{
    public readonly double Magnitude { get; } = Math.Sqrt(dx * dx + dy * dy);
    public readonly double Direction { get; } = Math.Atan2(dy, dx);
}
```

Another common use for primary constructors is to specify parameters for dependency injection. The following code creates a simple controller that requires a service interface for its use:

public interface IService
{
    Distance GetDistance();
}

```C#
public class ExampleController(IService service) : ControllerBase
{
    [HttpGet]
    public ActionResult<Distance> Get()
    {
        return service.GetDistance();
    }
}
```

