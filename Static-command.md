Static command is simple way to call method on server. It only posts method identifier and arguments to server, not entire ViewModel and the server just deserializes the arguments and executes the method. It also supports action filters, so you can use it for authenticated functions and of course does CSRF protection.
### Defining method
The method is typically defined in ViewModel class as static method or in sub-ViewModel as instance method. If it's instance method the context (sub-viewModel) is passed as a argument in the HTTP request. To prevent injection attacks the method must have `[StaticCommandCallable]` attribute on it.
```C#
[Authorize("goldCustomer, developer")]
[StaticCommandCallable]
public static void PrepareAvianCarriersForMe(int count)
{
    
}
```
This method can be called from client if it is authenticade with `goldCustomer` or `developer` role.
### Using `staticCommand` binding
You can simply call it from dothtml markup.
```
<dot:Button Text="Prepare the carriers" Click="{staticCommand: MyViewModel.PrepareAvianCarriersForMe(12)}" />
```
### Calling it from Javascript
If you are some more complex application or component and writing some JS that wants to communicate wish server via some API, you can use static commands to accomplish it. Just call the `dotvvm.staticCommandPostback`. The first argument is root ViewModel name, it will be 'root'. Second argument is the method identifier. It is "{assembly qualified name of the type}.{method name}". Then you pass the arguments. If you are calling static method the first argument is null otherwise its the context. And finally you can optionally pass the success callback and error callback.