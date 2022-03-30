# IIS and HttpClient

* Если после выполнения запроса к IIS <u>не вызывается</u> ```HttpClient.Dispose()``` и клиентское приложение завершает работу, т.е. инициирует закрытие TCP-соединения, то сокеты на стороне клиента и IIS закрываются сразу же и освобождают ресурсы.
* Если после выполнения запроса к IIS вызывается ```HttpClient.Dispose()```, т.е. клиентское приложение инициирует закрытие TCP-соединения, то сокет на стороне клиента переходит в статус TIME_WAIT и ресурсы освобождаются только через определенное время. На стороне же IIS сокет сразу закрывается и ресурсы освобождаются.
* ```HttpClient``` наследуется от ```HttpMessageInvoker```, который, по умолчанию, инциализируется ```HttpMessageInvoker(new HttpClientHandler(), disposeHandler: true)```. ```HttpClientHandler``` содержит содержит поле ```private SocketsHttpHandler _underlyingHandler```. Свойство ```SocketsHttpHandler.PooledConnectionIdleTimeout``` определяет как долго соединение может быть неактивным и находиться в пуле (по умолчанию, 1 мин).  
В IIS есть настройка ```IIS -> Advanced settings -> Limits -> Connection Time-out (seconds))``` (Period of time (in seconds) a connection can remain inactive before being disconnected).  
Если ```Connection Time-out``` > ```SocketsHttpHandler.PooledConnectionIdleTimeout```, то если после выполнения запроса к IIS <u>не вызывается</u> ```HttpClient.Dispose()``` и клиентское приложение продолжает работу, то TCP-соединения остается открытым в течение ```Connection Time-out```. По истечении данного периода времени IIS инициирует закрытие соединения, сокеты на стороне клиента и IIS закрываются и ресурсы освобождаются.  
Если же ```Connection Time-out``` < ```SocketsHttpHandler.PooledConnectionIdleTimeout```, то если после выполнения запроса к IIS <u>не вызывается</u> ```HttpClient.Dispose()``` и клиентское приложение продолжает работу, то TCP-соединения остается открытым в течение ```SocketsHttpHandler.PooledConnectionIdleTimeout```. По истечении данного периода времени клиент инициирует закрытие соединения, сокет на стороне клиента переходит в статус TIME_WAIT и ресурсы освобождаются только через определенное время. На стороне же IIS сокет сразу закрывается и ресурсы освобождаются.  


# Application Pool settings
### H3
#### H4
##### H5
###### H6
asdasd
asd
sa
d
sa
d
as
d
sad

asd

asd
s
a
da
s
da
sd