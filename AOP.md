# Define

```C#
interface IClient
{
    Task SendMsg(string msg);
    Task<int> Add(int a, int b);
}
```

## 1. Proxy Method

Implement IInvokerProxy

```C#
class InvokeProxy: IInvokerProxy
{
    public object Invoke(MethodInfo targetMethod, object[] args)
    {
        // use targetMethod and args get result
        // var result = ...
        return result;
    }
}
```

Proxy Method

```C#
IClient ClientProxy = MethodProxy.CreateProxy<IClient>(new InvokeProxy());
```

## 2. Intercept Method

Implement Interface

```C#
class Client: IClient
{
    //...
}
```

Intercept Method

```C#
Client Client = new Client();
IClient ClientProxy = MethodProxy.Intercept<IClient>(Client, BeforeInvokeEventHanlder, AfterInvokeEventHanlder);
```


# Use

```C#
await ClientProxy.SendMsg("OK");
var sum = await ClientProxy.Add(1, 2);
```