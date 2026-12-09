# Hello Server: extensión TDD

Documentación breve de la extensión TDD sobre el ejemplo Hello Server.

## 1. Entorno reproducible y línea base

- Java: OpenJDK 25.0.4.1
- Maven Wrapper: Apache Maven 3.9.11 (wrapper 3.3.4)
- Spring Boot: 4.0.5

Comandos de verificación:

```bash
./mvnw --version
./mvnw test
```

Resultado inicial de la suite:

```text
Tests run: 3, Failures: 0
```

## 2. Ciclo TDD (RED -> GREEN)

Primero se añade la prueba `reportsInfo` para el nuevo contrato. La ejecución falla porque el endpoint todavía no existe:

```bash
./mvnw test -Dtest=HelloControllerTest#reportsInfo
```

Fallo esperado:

```text
Status expected:<200> but was:<404>
```

Después se implementa `@GetMapping("/api/info")` en `HelloController` y se ejecuta la suite completa:

```bash
./mvnw test
```

Resultado:

```text
Tests run: 4, Failures: 0
```

## 3. Evidencia HTTP real

Con la aplicación en ejecución:

```bash
curl --include http://localhost:8080/api/info
```

Salida exacta:

```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Wed, 09 Dec 2026 15:52:33 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

La cabecera `Date` corresponde al momento de la captura y cambia en cada ejecución.

## 4. Recorrido de la petición y serialización JSON

`curl` actúa como cliente: abre una conexión TCP contra `localhost:8080`, donde escucha el proceso persistente de Tomcat embebido que arrancó Spring Boot. Tomcat recibe y analiza la petición HTTP y la entrega a `DispatcherServlet`, que resuelve la ruta `GET /api/info` y la despacha al método correspondiente de `HelloController`.

El controlador devuelve un `Map` de Java, pero ese objeto no viaja como tal por la red. Para construir la respuesta HTTP, Spring usa un conversor de mensajes (Jackson) que serializa el mapa a texto JSON y lo codifica en bytes. Esos bytes son el cuerpo de la respuesta, acompañados de `Content-Type: application/json`; el cliente los recibe e interpreta como JSON.
