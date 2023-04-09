# CORS en C# con .NET 6

## Tabla de Contenidos

- [Introducción a CORS](#introducción-a-cors)
- [Casos de Uso](#casos-de-uso)
- [Configuración de CORS en C# con .NET 6](#configuración-de-cors-en-c-con-net-6)
  - [1. Instalar paquete NuGet](#1-instalar-paquete-nuget)
  - [2. Configurar Startup.cs](#2-configurar-startupcs)
  - [3. Aplicar políticas de CORS a los controladores](#3-aplicar-políticas-de-cors-a-los-controladores)

## Introducción a CORS

CORS (Cross-Origin Resource Sharing) es un mecanismo que permite a muchas solicitudes de recursos (por ejemplo, imágenes, estilos y scripts) en una página web realizarse a un servidor con un dominio diferente al de la página. El intercambio de recursos entre orígenes está restringido por defecto por la política de mismo origen (Same-Origin Policy), que es una medida de seguridad implementada en los navegadores.

El CORS permite relajar estas restricciones y permitir que un servidor responda a solicitudes de diferentes orígenes, especificando qué orígenes son permitidos y qué métodos HTTP y encabezados pueden ser utilizados.

## Casos de Uso

Algunos casos de uso comunes de CORS incluyen:

1. **Aplicaciones web públicas**: Permitir a aplicaciones web de terceros acceder a recursos de tu API.
2. **Desarrollo local**: Permitir que una aplicación en desarrollo (localhost) acceda a una API en producción o en otro servidor.
3. **Microservicios**: Cuando se tienen varios servicios en diferentes dominios, CORS permite la comunicación entre ellos.

## Configuración de CORS en C# con .NET 6

### 1. Instalar paquete NuGet

Antes de configurar CORS, es necesario instalar el paquete NuGet `Microsoft.AspNetCore.Cors`. Ejecute el siguiente comando en la terminal:

```bash
dotnet add package Microsoft.AspNetCore.Cors
```

### 2. Configurar Startup.cs
En el archivo **Startup.cs**, siga estos pasos para configurar CORS:

1. En el método **ConfigureServices**, agregue el siguiente código para registrar CORS y definir una política con los orígenes permitidos, métodos HTTP y encabezados:

```csharp
services.AddCors(options =>
{
    options.AddPolicy("MyCorsPolicy", builder =>
    {
        builder.WithOrigins("http://example.com", "http://localhost:3000")
               .AllowAnyMethod()
               .AllowAnyHeader()
               .AllowCredentials();
    });
});

```

Reemplace **http://example.com** y **http://localhost:3000** con los orígenes que desee permitir.

En el método **Configure**, agregue el siguiente código para habilitar CORS y aplicar la política definida anteriormente:
```csharp
app.UseCors("MyCorsPolicy");
```
Asegúrese de que la llamada a `UseCors` esté antes de `UseEndpoints`.

### 3. Aplicar políticas de CORS a los controladores
Para aplicar la política de CORS a un controlador específico, agregue el atributo `[EnableCors]` al controlador y especifique el nombre de la política:
```csharp
using Microsoft.AspNetCore.Cors
```