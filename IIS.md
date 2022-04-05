# Important considerations

* [IIS Thread Pool](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool) != CLR Thread Pool
* Процесс может иметь только один пул потоков. В конфигурационном файле можно установить минимальное кол-во потоков [MinThreads](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/threading) для пула потоков при старте приложения. Во время выполнения программы необязательно, что все MinThreads будут созданы сразу, но если потребуется новый поток, то он будет создан **моментально**. При превышении порога MinThreads далее новые потоки будут создаваться с задержкой (500 ms), а если поток не используется определенное время, то он удаляется.

---

# Sites -> Advanced settings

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
## Пример

Настройки: ```maxConnections = 11```, ```queueLength = 10```.  
Отправляем параллельно 12 запросов, которые должны выполняться в течение часа. Поскольку запросов 12 и ```maxConnections = 11```, то одновременно может быть установлено 11 TCP-соединений. Но ```queueLength = 10```, поэтому 2 запроса завершатся с кодом 503 (Service Unavalaible).  

---

## Process Model

* ```Shutdown Time Limit (seconds) [shutdownTimeLimit]```  
Period of time (in seconds) a worker process is given to finish processing requests and shut down. If the worker process exceeds the shutdown time limit, it is terminated.  
Если остановить ```Application Pool```, но оставить включенным ```Site```, то процесс ```w3wp.exe (связанный с этим пулом)```, будет работать в течение ```Shutdown Time Limit``` и запустить пул заного в течение этого периода времени не получится.

---

## Links
[IIS monitoring and optimization](https://www.leansentry.com/guide?preview=true)
[IIS thread pool (Expert guide)](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool)  
[Runtime configuration options for threading](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/threading)  
[IIS maximum number of connections and queue lengths](https://topic.alibabacloud.com/a/iis-maximum-number-of-connections-and-queue-lengths_8_8_31091278.html)
[Modifying the Queue Length for Exchange App Pools in IIS](https://technet440.rssing.com/chan-6827930/article14521.html)