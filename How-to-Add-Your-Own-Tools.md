# How to Add Your Own Tools

The core value of **Sum.Mcp.Net** is enabling you to expose **your APIs & data sources** as MCP tools.

## 1) Create a Tool method
```csharp
public sealed class WeatherTool
{
    public Task<object> GetWeatherAsync(string city, CancellationToken ct = default)
    {
        // Example: call your weather API here
        var result = new { city, summary = "Sunny", celsius = 25 };
        return Task.FromResult<object>(result);
    }
}
```

## 2) Register it in startup
```csharp
// pseudo / example
var weather = new WeatherTool();
tools.Register("my.weather.get", async args =>
{
    var city = args.GetString("city") ?? "Tel Aviv";
    return await weather.GetWeatherAsync(city);
});
```

## 3) Call via MCP
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "my.weather.get",
    "arguments": { "city": "Tel Aviv" }
  }
}
```

## Tips
- Validate inputs and return structured JSON objects.
- Use meaningful `name` patterns (`vendor.domain.action`).
- Keep tools stateless; pass all required context in `arguments`.
- Log and measure each tool call.
