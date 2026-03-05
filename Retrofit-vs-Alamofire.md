| Característica                      | Retrofit (Android)                       | Alamofire (iOS)                         |
| ----------------------------------- | ---------------------------------------- | --------------------------------------- |
| Lenguaje                            | Java / Kotlin                            | Swift                                   |
| Tipo de librería                    | HTTP client REST                         | HTTP client REST                        |
| Conversión JSON                     | Automática con Gson/Moshi                | Automática con Codable                  |
| Soporte síncrono/asíncrono          | Sí (Retrofit Call / Coroutines / RxJava) | Sí (Closures, async/await, Combine)     |
| Declarativo                         | Sí, mediante interfaces y anotaciones    | No, más imperativo con closures         |
| Multipart / Uploads                 | Sí, mediante @Multipart                  | Sí, con upload requests                 |
| Logging / Interceptores             | OkHttp Interceptors                      | Alamofire EventMonitors / CustomLogging |
| Popularidad                         | Muy alta en Android                      | Muy alta en iOS                         |
| Integración con librerías reactivas | RxJava, Coroutines                       | Combine, Swift Concurrency              |
| Curva de aprendizaje                | Media                                    | Media            |
