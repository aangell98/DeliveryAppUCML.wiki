En este apartado se detalla como hemos llevado a cabo el proceso de calidad del proyecto. Para ello, hemos usado SonarQube para pasar los controles de calidad requeridos.
Los errores que ha detectado el programa fueron etiquetados como: Consistencia, Intencionabilidad, Adaptabilidad y Responsabilidad.

# **Metodología utilizada**

Se realizaron análisis con Sonar integrado con github actions garantizando un control de calidad continuo en cada commit. Las ramas analizadas fueron en un principio únicamente develop, para después ampliar el análisis a las ramas de release y master con el objetivo de poder llevar un control adecuado durante el despliegue de las versiones.

# **Resumen**

| Tipo error          | Antes | Después | Mejora |
|---------------------|-------|---------|--------|
| Consistencia        |    61 |       0 |   100% |
| Intencionalidad     |   103 |       0 |   100% |
| Adaptabilidad       |    20 |       0 |   100% |
| Responsabilidad     |     0 |       0 |   100% |
| **TOTAL**           |   184 |       0 |   100% |

Se consiguió una mejora del 100% respecto al código original.

# Desglose de errores por secciones:

## **ERRORES DE CONSISTENCIA**

**Los errores en la parte de consistencia han sido los siguientes:**

**- Update this logger to use ".class":** Este error nos dice que para inicializar el logger no se esta usando la interfaz LogoutSuccessHandler en vez de una clase concreta.

![image](https://github.com/user-attachments/assets/145f68ea-72e1-42fc-89fc-35671636329f)

**Solución**

![image](https://github.com/user-attachments/assets/bb842842-ae08-4e45-ab92-f5161e2428ba)

**- Rename this field "IUBusqueda" to match the regular expression '^[a-z][a-zA-Z0-9]*$':** ste error indica que el campo IUBusqueda en la clase GestorClientes no sigue la convención de nombres en Java.

![image](https://github.com/user-attachments/assets/c94742fe-def5-4e12-959c-d24af0170c62)

**Solución**

![image](https://github.com/user-attachments/assets/c12d2b70-b8d2-46d0-847d-7816ef301e73)

** - Remove this unused import 'jakarta.servlet.ServletException'**
**- Remove this unused import 'jakarta.servlet.http.HttpSession':** Estos tipos de errores de eliminar imports que no se usan han sido muy usuales en el codigo, por lo que pondremos un par de ejemplos, ya que son errores con soluciones muy simples.

![image](https://github.com/user-attachments/assets/8f9251e0-f930-41c6-a736-5eb3a49446c4)

**Solución**

![image](https://github.com/user-attachments/assets/95f0c42e-75fd-4444-b5c9-e390221f023a)

## **ERRORES DE INTENCIONABILIDAD**

**Los errores en la parte de intencionabilidad han sido los siguientes:**

**- Remove the parentheses around the "requests" parameter:** Este error simplemente nos pedia borrar unos parentesis que no hacian ninguna función y no eran necesarios.

![image](https://github.com/user-attachments/assets/872d32f4-f949-4802-8cb0-945d890deb6f)

**Solución**

![image](https://github.com/user-attachments/assets/cbfd7c7c-941a-4f7e-902c-6fb524addbd8)

**- Remove this unnecessary import: same package classes are always implicitly imported.**
**- Remove this unused import 'org.springframework.ui.Model':** Estos dos errores son iguales que los del apartado de consistencia, sin imports que no se usan y hay que eliminarlos en el código.

![image](https://github.com/user-attachments/assets/82c58d6a-ea71-419f-a728-81adea67eae9)

**Solución**

![image](https://github.com/user-attachments/assets/d99fc740-6801-4169-a7c9-6436121e4788)

**- Remove this useless assignment to local variable "pedido":** Este error nos indica que la variable "pedido" ha sido asignada pero no se usa en ningún lugar del código después de esta asignación.

![image](https://github.com/user-attachments/assets/9ec7020e-de9c-4902-b0ee-cb252cfe6eaf)

**Solución**

![image](https://github.com/user-attachments/assets/db0cacfd-54b1-41cd-a483-dcd70f67953f)

**- Remove usage of generic wildcard type:** Este error nos dice que evitemos el uso del tipo genérico comodín (?) en el retorno del método.

![image](https://github.com/user-attachments/assets/0f801baa-0ffa-417e-8321-413784531b25)

**Solución**

![image](https://github.com/user-attachments/assets/e9b7cfe4-200f-484d-b8bb-f482becd9233)

**- Format specifiers should be used instead of string concatenation:** Este error nos indica que en vez de concatenar cadenas en las instrucciones de registro de log, deberíamos utilizar especificadores de formato ({}) proporcionados por el framework de logging.

![image](https://github.com/user-attachments/assets/6e10254a-1baa-4461-8a19-63a67777b6df)

**Solución**

![image](https://github.com/user-attachments/assets/52c4bb39-e8c1-44ab-af4d-53dc67be4e26)
**- Use the built-in formatting to construct this argument:** Este error se produce porque utilizabamos la concatenación manual en vez de aprovechar las capacidades de formato del logger, como placeholders ({}).

![image](https://github.com/user-attachments/assets/332ddd05-fc8a-4f68-ac26-c79ed2732eed)

**Solución**

![image](https://github.com/user-attachments/assets/c57df936-31c5-4aa1-8534-7f9a0fde1a93)

**- Add a call to "setComplete()" on the SessionStatus object in a "@RequestMapping" method:** El error nos dice que falta una llamada a setComplete() en un controlador con anotación @SessionAttributes. Este método debe ser invocado cuando deseamos limpiar el atributo de sesión después de completar el flujo del controlador.

![image](https://github.com/user-attachments/assets/5d6e4fb3-cf15-415f-9a65-2cea7e72e80d)

**Solución**

![image](https://github.com/user-attachments/assets/be19cf44-b43c-4ccc-86c1-a8f40361ffc2)

**- Replace this lambda with method reference 'ItemMenu::getPrecio':** Este error indica que la expresión lambda utilizada para calcular el precio total puede simplificarse utilizando una referencia de método. Esto es posible porque la función lambda simplemente llama a un método en cada elemento del flujo. Este tipo de errores también has sido abundantes.

![image](https://github.com/user-attachments/assets/97724cc4-8d3a-43a3-87e5-a8a13243b49a)

**Solución**

![image](https://github.com/user-attachments/assets/a3018621-112b-4628-be35-25049de4b5a1)

**- Replace this usage of 'Stream.collect(Collectors.toList())' with 'Stream.toList()' and ensure that the list is unmodified:** Este error indica que podemos reemplazar el uso de Stream.collect(Collectors.toList()) por Stream.toList(). Este error también ha sido abundante en el código.

![image](https://github.com/user-attachments/assets/55221820-e5f8-43d4-b800-eb0373e45627)

**Solución**

![image](https://github.com/user-attachments/assets/61d790d2-808d-4d2c-bb6e-93bc02ed267c)

**- Call "restauranteOpt.isPresent()" or "!restauranteOpt.isEmpty()" before accessing the value:** Este error ocurre porque el código intenta acceder al valor dentro de un Optional sin verificar adecuadamente si está presente o no, lo que puede llevar a un NoSuchElementException.

![image](https://github.com/user-attachments/assets/d474a747-e3aa-4ff0-8c86-3c2c5b719afb)

**Solución**

![image](https://github.com/user-attachments/assets/d128d75c-2246-43ec-b59a-6af0158bd800)

**- Use try-with-resources or close this "Statement" in a "finally" clause:** Este error nos dice que debemos asegurarnos de cerrar el "Statement" después de usarlo.

![image](https://github.com/user-attachments/assets/b21ebeb0-34d9-4d49-b8d9-4aedbdc44499)

**Solución**

![image](https://github.com/user-attachments/assets/1a89eba3-8515-4549-aa88-f0bcb92daa14)

**- Change the visibility of this constructor to "protected":** Este error nos dice que cambiemos el contructor de public a protected de un método.

![image](https://github.com/user-attachments/assets/465f65da-ea25-4828-bd3b-373b7894230a)

**Solución**

![image](https://github.com/user-attachments/assets/25776b49-827a-4910-9c14-1c7c3a295ae5)

**- Replace this instanceof check and cast with 'instanceof UserDetails userdetails':** Este error nos indica que usemos el patrón de coincidencia de tipo introducido en Jva 16, que nos permite combinar el operador "instanceof" con una declaración de variable.

![image](https://github.com/user-attachments/assets/a79800ab-9c26-4e0b-aeae-8352f3d68e85)

**Solución**

![image](https://github.com/user-attachments/assets/ae1a768f-f1fe-4405-9a23-24e891fdeb68)

**- Remove this and every subsequent useless "eq(...)" invocation; pass the values directly:** Este error nos dice que eliminemos las invocacciones ineccesarias a eq(), y que en su lugar, pasemos los valores directamente en la llamada a "verify".

![image](https://github.com/user-attachments/assets/4f10f13b-7e82-456e-8a4f-dfcbb2f4bdc5)

**Solución**

![image](https://github.com/user-attachments/assets/eecbd989-570c-4a26-88f5-db5343d48677)

**- Immediately return this expression instead of assigning it to the temporary variable "usuario":** Este error nos idica que retornemos directamente la nueva instancia de "Usuario" en lugar de asignarla a una variable temporal.

![image](https://github.com/user-attachments/assets/606422b7-3c37-4d8e-953a-e2763f87790a)

**Solución**

![image](https://github.com/user-attachments/assets/d56d3467-949b-430b-b59a-48b13f9ab8d6)

**- Add a nested comment explaining why this method is empty, throw an UnsupportedOperationException or complete the implementation:** Este error simplemente nos pedia que comentasemos el porque el método "contextLoads" está vacío.

![image](https://github.com/user-attachments/assets/ba12d0fa-d2fb-4dab-8eaf-2482c237518a)

**Solución**

![image](https://github.com/user-attachments/assets/da247577-77e8-47bb-8335-6a1cad6df3b6)

**- Remove this 'public' modifier:** Este error nos decía de eliminar el modificador public porque en esta clase, porque al ser una clase prueba no necesitan ser públicas.

![image](https://github.com/user-attachments/assets/e778dc82-5a39-48ca-9ab8-5c5c9c6659a8)

**Solución**

![image](https://github.com/user-attachments/assets/595df0c8-1aa2-4073-af2d-c39a61ac359d)

**- "entityManager" is the name os a field in "EntidadDAO":** 

![image](https://github.com/user-attachments/assets/2b92e74f-58cc-4e3b-ba80-6705d6b61325)

## **ERRORES DE ADAPTABILIDAD**

**Los errores en la parte de adaptabilidad han sido los siguientes:**

**- Refactor this method to not always return the same value:**

![image](https://github.com/user-attachments/assets/f9ae45bc-768d-48da-9e51-5a1c9f916cfb)

**- Rename "usuario" which hides the field declared at line 33:** Este error también ha sido abundante en varios fragmentos a lo largo del código, y pide renombrar la variable local en el método correspondiente de cada variable.

![image](https://github.com/user-attachments/assets/ac5e8e39-0e18-4356-a7c5-ed979d8d2272)

**Solución**

![image](https://github.com/user-attachments/assets/49336935-b08d-4e08-b52e-78b5f7448a78)

**- Replace this use of System.out by a logger:** Este error nos pide reemplazar el System.out por un logger.

![image](https://github.com/user-attachments/assets/5059b5da-349c-483e-9fcc-40b3adf8bb58)

**Solución**

![image](https://github.com/user-attachments/assets/1ec6d4b5-15ff-43d0-ad21-50ca9dc4757f)

**- Define a constant instead of duplicating this literal "repartidor" 4 times:** Otro error muy común a lo largo del código ha sido este que nos pide definir diferentes constantes, en vez de duplicarlas a lo largo del código.

![image](https://github.com/user-attachments/assets/60df50e4-b9e9-41e7-8e06-467e04afe179)

**Solución**

![image](https://github.com/user-attachments/assets/1bd456ae-5491-4e2b-bd08-c6713fbc7a63)

**- Format specifiers should be used instead of string concatenation:** Este error nos pide que en vez de concatenar cadenas, deberíamos utilizar especificadores de formato. 

![1](https://github.com/user-attachments/assets/129eee0e-fbcd-4299-aa54-101d1a6d960f)

**Solución**

![2](https://github.com/user-attachments/assets/08331590-56b6-4407-a8ad-abb060638823)

**- Remove this unused import 'com.fasterxml.jackson.annotation.JsonBackReference':** Este error nos pide eliminar la biblioteca com.fasterxml.jackson.annotation.JsonBackReference', porque no se esta utilizando. 

![image](https://github.com/user-attachments/assets/8d660226-7b3f-4f53-96b9-38611cf95ba7)

**- "entityManager" is the name of a field in "EntidadDAO":** Este error nos pide cambiar el nombre de entityManager. 

![image](https://github.com/user-attachments/assets/a4ae9ba2-e54a-46f1-9480-eaa1f6f64c47)

**- Remove this unused import 'es.uclm.delivery.dominio.entidades.CodigoPostal': Este error nos pide que eliminemos la biblioteca es.uclm.delivery.dominio.entidades.CodigoPostal, porque no se esta utilizando. 

![image](https://github.com/user-attachments/assets/479b5429-f5eb-40cb-bee7-7737cbd81ad1)

**- Remove this unused import 'org.springframework.ui.Model':** Este error no pide que eliminemos la biblioteca org.springframework.ui.Model, porque no se esta usando. 

![image](https://github.com/user-attachments/assets/68c9f009-c9d8-40b6-9672-ceebf846ff31)

**- Remove usage of generic wildcard type:** Este error nos pide eliminar el tipo genérico comodín (?), para obtener mayor claridad. 

![image](https://github.com/user-attachments/assets/2748ce7e-c160-4cc1-b661-474f925d359a)

**Solución:**

![image](https://github.com/user-attachments/assets/89e067f6-028a-431c-a122-09ac32e61a20)

**- Catch a list of specific exception subtypes instead:** Este error nos pide que utilicemos excepciones mas especificas. 

![image](https://github.com/user-attachments/assets/a403f305-1384-44ca-ae10-704e3df64f47)

**Solución:** 

![image](https://github.com/user-attachments/assets/5563016a-661b-47eb-8b7b-1f4a5ec834a6)

**- Remove this unused import 'jakarta.persistence.EntityManager':** Este erro nos pide que eliminemos la biblioteca jakarta.persistence.EntityManager, porque no se esta utilizando. 

![image](https://github.com/user-attachments/assets/f94d51db-aabc-4765-899e-68fc1e6b2ded)

**- Remove this unused import 'jakarta.persistence.PersistenceContext':** Este error nos pide que eliminemos la biblioteca jakarta.persistence.PersistenceContext, porque no se esta utilizando. 

![image](https://github.com/user-attachments/assets/6fcc98bc-9a6e-4ea5-b4d4-58240f0d4c64)

**- Change the visibility of this constructor to "protected":** Este erro nos pide que cambiemos la visibilidad public del constructor a protected.

![image](https://github.com/user-attachments/assets/7bff3f17-494d-4f92-b3ce-32c388f58b54)

**Solución**: 

![image](https://github.com/user-attachments/assets/f42190fd-ce5a-4b03-b07e-afe32b925924)

**- Remove this unused import 'java.util.Optional':** Este erro nos pide que eliminemos la biblioteca java.util.Optional, porque no se esta utilizando.

![image](https://github.com/user-attachments/assets/d404d33a-886d-4ce9-98a1-7dd8e9c831bd)

**- Catch a list of specific exception subtypes instead:** Este error nos pide que utilicemos excepciones mas especificas. 

![image](https://github.com/user-attachments/assets/9eb74511-e01c-44fa-8b70-8b8c78f41edf)

**Solución:** 

![image](https://github.com/user-attachments/assets/b9917416-e58d-4f05-bfaa-17bef7ec8c4b)

**- Remove this unused import 'java.util.stream.Collectors':** Este error nos pide que eliminemos la biblioteca java.util.stream.Collectors, ya que no se esta usando. 

![image](https://github.com/user-attachments/assets/d3ecf950-4d7c-41ac-b06e-04ccb1c89e8f)


## **ERRORES DE RESPONSABILIDAD**

**En cuánto a los errores de responsabilidad no hemos detectado ningún error en nuestro código.**
