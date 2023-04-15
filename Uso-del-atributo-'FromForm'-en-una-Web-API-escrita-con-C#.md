En una Web API escrita con C#, el atributo "FromForm" se utiliza para especificar que el valor de un parámetro de acción debe ser obtenido desde los datos de un formulario HTML en una solicitud HTTP POST.

En una solicitud HTTP POST, los datos del formulario HTML se envían en el cuerpo de la solicitud. El atributo "FromForm" se utiliza para indicar que el valor de un parámetro de acción debe ser extraído del cuerpo de la solicitud como datos de formulario.

A continuación, se muestra un ejemplo de cómo se utiliza el atributo "FromForm" en una acción de controlador de Web API:
```csharp
[HttpPost]
public ActionResult CreatePerson([FromForm] string name, [FromForm] int age)
{
    // Lógica de la acción aquí
    return Ok();
}
```

En el ejemplo anterior, la acción "CreatePerson" se define como un método HTTP POST. Los parámetros de la acción "name" y "age" están anotados con el atributo "FromForm", lo que indica que sus valores deben ser obtenidos desde los datos de formulario en el cuerpo de la solicitud HTTP.

Al anotar los parámetros de la acción con el atributo "FromForm", se le indica al enlace de modelo de ASP.NET que extraiga los valores de los datos de formulario en el cuerpo de la solicitud HTTP y los asigne a los parámetros correspondientes en la acción de controlador.

Es importante tener en cuenta que el atributo "FromForm" solo debe usarse en acciones que manejen solicitudes HTTP POST y que esperen datos de formulario en el cuerpo de la solicitud. Para otras solicitudes HTTP, como GET o PUT, se utilizan otros atributos de enlace de modelo, como "FromQuery" o "FromBody".

En resumen, el atributo "FromForm" se utiliza en una Web API escrita con C# para especificar que el valor de un parámetro de acción debe ser obtenido desde los datos de un formulario HTML en una solicitud HTTP POST. Al anotar los parámetros de la acción con el atributo "FromForm", se le indica al enlace de modelo de ASP.NET que extraiga los valores de los datos de formulario en el cuerpo de la solicitud HTTP y los asigne a los parámetros correspondientes en la acción de controlador.