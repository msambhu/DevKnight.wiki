The following illustrates how to add an additional parameter to an event trap.

Create a method that takes the standard parameters of an Event Handler, plus the extra parameter. In this case, the parameter is an integer.
```csharp
void MyEventTrapWithParameter(object sender, EventArgs e, int MyExtraParam)
{
   // do some stuff here
}
```
Our method needs to be specified during event registration. However, the standard Event Handler takes only 2 parameters. Use a lambda expression as an adapter. This can be done in 2 ways.