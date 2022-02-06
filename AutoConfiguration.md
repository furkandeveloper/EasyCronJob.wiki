## Usage

Would you like to automatically register the cron jobs you created?

If your answer is yes, you can do this by following the steps below.

* Install `EasyCronJob.AutoConfigurer` from [Nuget](https://www.nuget.org/packages/EasyCronJob.AutoConfigurer)
* In the appsettings env file, define it as follows.
```json
"CronJobs": {
    "ConsoleCronJob": {
      "CronExpression": "*/10 * * * * *",
      "TimeZoneInfo": "Local",
      "CronFormat": "IncludeSeconds"
    },
    "MyJob": {
      "CronExpression": "*/2 * * * *",
      "TimeZoneInfo": "Local",
      "CronFormat": "Standard"
    }
  }
```
* Add the following codes to `Startup.cs`.
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.InitializeCronServices();
    services.AutoConfigurer();
}
```
* Sit back and sip your coffee.