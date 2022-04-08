# Important considerations

* [IIS Thread Pool](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool) != CLR Thread Pool
* Процесс может иметь только один CLR Thread Pool. В конфигурационном файле можно установить минимальное кол-во потоков [MinThreads](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/threading) для пула потоков при старте приложения. Во время выполнения программы необязательно, что все MinThreads будут созданы сразу, но если потребуется новый поток, то он будет создан **моментально**. При превышении порога MinThreads далее новые потоки будут создаваться с задержкой (500 ms), а если поток не используется определенное время, то он удаляется.
* [How to correctly reset, restart, and recycle IIS websites:](https://www.leansentry.com/guide/reset-restart-recycle-iis)

| Change  | How it’s applied |
| ------------- | ------------- |
| IIS website and application pool changes (applicationHost.config) | WAS and W3SVC automatically detect changes to website and application pool definitions, and reflect them into the Http.sys listener configuration on the fly.  |
| Web.config (application level)  | IIS triggers a restart of the affected application.  |
|[IIS registry keys](https://docs.microsoft.com/en-us/troubleshoot/developer/webapps/iis/general/use-registry-keys)|Changes are NOT detected automatically, must recycle affected application pool to pick up.|
|...|...|

---

# Sites -> Advanced settings

## General

* ```Preload Enabled [preloadEnabled]```  
If true, preload feature is enabled for the application.  
Если ```True```, то при запуске ```Application Pool``` посылается фейковый запрос для инициализации веб-приложения. Изменить фейковый запрос можно как для всего пула, так и для конкретного приложения в пуле:  
  * Перейти в Site -> Configuration Editor
  * Section: system.webServer/applicationInitialization
  * From: "AppName Web.config" (для конкретного приложения), "ApplicationHost.config \<location path='AppPoolName'/\>" (для всего пула)
  * Раскрыть строку "(Collection)" и добавить "Item" в коллекцию, указав значения для "initializationPage".  
![IIS 2022-04-08 174621](https://user-images.githubusercontent.com/43244677/162482491-2469c9f8-625e-4d31-ba0e-2bb0c9c0963c.png)  
  * В строке "doAppInitAfterRestart" установить "True".

  Дополнительно для IIS необходимо установить модуль ```ApplicationInitializationModule``` и параметр пула ```Start Mode = AlwaysRunning``` в разделе ```General```.  
  **Recommended value**: True.

## Limits

* ```Connection Time-out (seconds) [connectionTimeout]```  
Period of time (in seconds) a connection can remain inactive before being disconnected.  
Если в течение этого периода времени TCP-соединение неактивно, то IIS закрывает его.  
**Default value**: 120
* ```Maximum Concurrent Connections [maxConnections]```  
Maximum number of concurrent connections permitted by HTTP.sys. Connections that exceed this limit receive a "Service Unavaliable" response (by default, an HTTP 503 error).  
Определяет максимальное кол-во одновременных TCP-соединений.  
**Default value**: 4294967295.  
**Recommended value**: 1000-5000.

---

# Application Pools -> Advanced settings

## General

* ```Queue Length [queueLength]```  
Maximum number of requests that HTTP.sys will queue for the application. When the queue is full, new requests receive a 503 "Service Unavalaible" response.  
* ```Start Mode [startMode]```  
Configures application pool to run in On Demand Mode or Always Running Mode.  

| AppPool state  | Site state | Action on AppPool | Result |
| ------------- | ------------- | ------------- | ------------- |
|❌|❌|Start|-|
|✔️|❌|Stop/Recycle|-|
|✔️|❌|Stop/Recycle|-|


Если ```Start Mode = OnDemand```, то при запуске```Application Pool```, который был остановлен, новый процес ```w3wp.exe``` будет создан только после первого запроса к веб-приложению.  
Если ```Start Mode = AlwaysRunning```, то при запуске```Application Pool```, который был остановлен, новый процес ```w3wp.exe``` будет создан сразу же, даже если еще не было запросов от клиента, но веб-приложение будет запущено только после первого запроса.  
**Recommended value**: AlwaysRunning.  
**PowerShell**: ```appcmd set apppool $AppPool -startMode:AlwaysRunning```

**Пример**  
Настройки: ```Maximum Concurrent Connections = 30```, ```Queue Length = 11```.  
Отправляем параллельно 25 запросов, которые должны выполняться в течение часа.  
В итоге: 4 запроса завершаются с кодом 503 (Service Unavalaible), 11 запросов находятся в очереди, и только 10 запросов обрабатываются параллельно. При этом TCP-соединения устанаваливаются для 21 (11 + 10) запроса.  
По непонятной причине только 10 запросов обрабатываются параллельно, что, возможно, связано с [IIS Thread Pool](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool) или с количеством фиизческих ядер (6 штук).  

---

## Process Model

* ```Shutdown Time Limit (seconds) [shutdownTimeLimit]```  
  Period of time (in seconds) a worker process is given to finish processing requests and shut down. If the worker process exceeds the shutdown time limit, it is terminated.  
  * Если остановить (**Stop**) ```Application Pool```, но оставить включенным ```Site```, то процесс ```w3wp.exe (связанный с этим пулом)``` продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент остановки пула, но не дольше чем ```Shutdown Time Limit```. Новые запросы будут отклоняться, а запустить пул заного в течение этого периода времени не получится.  
  * Если перезапустить (**Recycle**) ```Application Pool```, но оставить включенным ```Site```, то процесс ```w3wp.exe (связанный с этим пулом)``` продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент остановки пула, но не дольше чем ```Shutdown Time Limit```. При этом сразу же параллельно будет создан новый процесс ```w3wp.exe (связанный с этим пулом)``` для обработки новых запросов.  
  * Если остановить (**Stop**) ```Site```, но оставить включенным ```Application Pool```, то сразу же параллельно будет создан новый процесс ```w3wp.exe (связанный с этим пулом)```, а прежний процесс продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент остановки пула, но не дольше чем ```Shutdown Time Limit```.  

  <u>Новый процесс ```w3wp.exe``` создается параллельно прежнему процессу, только если параметр пула ```Disable Overlapped Recycle = FALSE```.</u>  
**Recommended value**: 2 * Average Request Processing Time (seconds).  

## Rapid-Fail Protection

* ```"Service Unavailable" Response Type [loadBalanaceCapabilities]```  
If set to HttpLevel and the application pool is stopped, HTTP.sys will return an HTTP 503 error. If set to TcpLevel, HTPP.sys will reset the connection. This is useful if a load balancer recognizes one of the response types and subsequently redirects it.  
Для ```"Service Unavailable" Response Type = HttpLevel``` в случае если ```Application Pool``` остановлен или превышено число одновременных подключений, то IIS вернет ошибку 503. На стороне IIS сокет перейдет в статус ```TIME_WAIT```, на стороне клиента эти же TCP-соединения сразу будут закрыты и ресурсы освобождены.  
Для ```"Service Unavailable" Response Type = TcpLevel``` в случае если ```Application Pool``` остановлен или превышено число одновременных подключений, то IIS разорвет TCP-соединения. На стороне клиента и IIS сокеты закроются и ресурсы будут освобождены. На стороне клиента в случае использования ```async/await-запросов``` возникнет ```HtttpRequestException```, но иногда сервер может вернуть ошибку 500 (Internal Server Error).  
**Recommended value**: TcpLevel, чтобы сокет не переходил в статус ```TIME_WAIT``` на стороне IIS и ресурсы освобождались сразу. Клиенту станет сложнее распознавать ошибку 503 (Service Unavailable), но такая ситуация может возникнуть, только если при настройке IIS не будет правильно учтена нагрузка на сервис.  

## Recycle

* ```Disable Overlapped Recycle [disallowOverlappingRotation]```  
If true, the application pool recycle will happen such that the existing worker process exits before another worker process is created. Set to true if the worker process loads an application that does not support multiple instances.  
Если ```False```, то, например, при перезапуске (**Recycle**) ```Application Pool``` или изменении его конфигурации, или при перезапуске (**Restart/Start/Stop**) ```Site``` или изменении его конфигурации, параллельно текущему процессу ```w3wp.exe``` сразу же будет создан новый. Прежний процесс продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент перезапуска, но не дольше чем ```Shutdown Time Limit```. Новые запросы будут отправляться свежему процессу ```w3wp.exe```.  
Если ```True```, то новый процесс ```w3wp.exe``` будет создан только тогда, когда клиент отправит очередной запрос.  
**Recommended value**: False.  
* ```Disable Recycling for Configuration Changes [disallowRotationOnConfigurationChanges]```  
If true, the application pool will not recycle when its configuration is changed.  
Если ```Disable Recycling for Configuration Changes = TRUE```, то при изменении конфигурации ```Application Pool``` процесс ```w3wp.exe``` не будет перезапущен, но настройки будут применены.  
Данный параметр не влияет на конфигурацию для ```Site```, т.е если изменить конфигурацию ```Site```, то новый процесс ```w3wp.exe``` **будет создан** параллельно текущему процессу.  
<u>Новый процесс ```w3wp.exe``` создается параллельно c прежнему процессу, только если параметр пула ```Disable Overlapped Recycle = FALSE```.</u>  
**Recommended value**: True.  

---

## [AppCmd.exe](https://docs.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe)

Check installed modules:  

```powershell
appcmd list config /section:globalModules
```

---

## IIS setup

Run a powershell script as Administartor:

```powershell
# IIS features can be installed via "Turn Windows features on or off"
dism /online /enable-feature /featurename:IIS-RequestMonitor # Turn Windows features on or off -> Internet Information Services -> World Wide Web Services -> Health and Diagnostics -> Request Monitor
dism /online /enable-feature /featurename:IIS-ApplicationInit # Turn Windows features on or off -> Internet Information Services -> World Wide Web Services -> Application Development Features -> Application Initialization

```

---

## Links
[IIS monitoring and optimization](https://www.leansentry.com/guide?preview=true)
[IIS thread pool (Expert guide)](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool)  
[Runtime configuration options for threading](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/threading)  
[IIS maximum number of connections and queue lengths](https://topic.alibabacloud.com/a/iis-maximum-number-of-connections-and-queue-lengths_8_8_31091278.html)
[Modifying the Queue Length for Exchange App Pools in IIS](https://technet440.rssing.com/chan-6827930/article14521.html)  
[Getting Started with AppCmd.exe](https://docs.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe)  
[Introduction to ApplicationHost.config](https://docs.microsoft.com/en-us/iis/get-started/planning-your-iis-architecture/introduction-to-applicationhostconfig)  
[Auto Application Inialization (Preload) on IIS](https://abhimantiwari.github.io/blog/Application-Initialization/)  
[Application Initialization <applicationInitialization>](https://docs.microsoft.com/en-us/iis/configuration/system.webserver/applicationinitialization/)
[IIS 8.0 Application Initialization](https://docs.microsoft.com/en-us/iis/get-started/whats-new-in-iis-8/iis-80-application-initialization)  
[IHostedService StopAsync and OnStopping/OnStopped events not called with IIS preload enabled](https://github.com/dotnet/aspnetcore/issues/28089)  
