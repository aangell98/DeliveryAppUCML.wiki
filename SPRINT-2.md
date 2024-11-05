Inicio del SPRINT 2
![image](https://github.com/user-attachments/assets/d5eb4e6b-3ede-44da-96c8-d94a5c8e1c04)

## **Sprint 2: Objetivos y Planificación**

### **Duración:**  
Dos semanas

### **Objetivo del Sprint:** 
Establecer todas las funcionalidades de cada Rol. Que el cliente pueda buscar resturantes ademas de realizar un pedido correctamente, incluyendo metodo de pago, el restaurante debe poder añadir, editar y eliminar los diferentes platos y menus, y por último que el repartidor pueda llevar a cabo un reparto correctamente.

## **Funcionalidades Planificadas**
El tablero Kanban se organiza en cinco columnas: Backlog, Ready, In Progress, In Review y Done, lo que permite al equipo visualizar y priorizar tareas.

**1. Backlog**

La columna "Backlog" contiene tareas identificadas como esenciales para el proyecto pero que aún no han sido iniciadas:

**Dar de alta/modificar menú:** Permitir que los administradores de restaurantes creen y editen sus menús. Esta funcionalidad implica un formulario que permite agregar platos y precios, lo que posibilita que los clientes vean la oferta actualizada en tiempo real.

**Servicio de entrega:** Este servicio conecta el menú seleccionado por el cliente con el proceso de entrega, desde el restaurante hasta el destino del cliente. El sistema debe calcular automáticamente el repartidor más adecuado en función de la distancia, disponibilidad y eficiencia histórica, enviando una notificación al repartidor seleccionado.

**Marcar favorito:** Esta funcionalidad permitirá a los clientes marcar como favoritos ciertos restaurantes durante la búsqueda. Esto les permite crear una lista personalizada de restaurantes preferidos, facilitando el acceso rápido en futuras ocasiones.

**Buscar restaurante:** Esta tarea permite a cualquier usuario, tanto registrado como anónimo, buscar y explorar la lista de restaurantes disponibles en la plataforma. La funcionalidad incluirá opciones de búsqueda para que los usuarios puedan encontrar fácilmente los restaurantes que mejor se ajusten a sus preferencias o ubicación.
 
**Realizar pedido:** Esta es una de las funcionalidades principales para los clientes, que les permite seleccionar un restaurante, añadir productos del menú a su pedido, y confirmar los detalles de entrega y pago. La implementación de esta funcionalidad también incluirá el cálculo automático del costo total.

**Registrar recogida pedido:** Esta funcionalidad está destinada a los repartidores, quienes deberán registrar la recogida de un pedido en el restaurante antes de entregarlo al cliente. Esto permite hacer un seguimiento de cada pedido y verificar que los repartidores cumplan con las instrucciones de entrega.

**Registrar entrega al cliente:** Una vez el repartidor haya entregado el pedido, el usuario marcará el pedido como entregado. La actualización en el sistema facilita la generación de métricas sobre la eficiencia del repartidor y la satisfacción del cliente, además de cerrar el proceso de pedido.









**2. Ready**

La columna "Ready" incluye tareas que están listas para comenzar y que se consideran prioritarias para lograr el objetivo del sprint. Estas tareas incluyen funcionalidades esenciales para la autenticación, gestión de roles, interfaz visual, y aspectos de seguridad:

**Dar de alta/modificar menú:** Permitir que los administradores de restaurantes creen y editen sus menús. Esta funcionalidad implica un formulario que permite agregar platos y precios, lo que posibilita que los clientes vean la oferta actualizada en tiempo real.

**Servicio de entrega:** Este servicio conecta el menú seleccionado por el cliente con el proceso de entrega, desde el restaurante hasta el destino del cliente. El sistema debe calcular automáticamente el repartidor más adecuado en función de la distancia, disponibilidad y eficiencia histórica, enviando una notificación al repartidor seleccionado.

**Marcar favorito:** Esta funcionalidad permitirá a los clientes marcar como favoritos ciertos restaurantes durante la búsqueda. Esto les permite crear una lista personalizada de restaurantes preferidos, facilitando el acceso rápido en futuras ocasiones.

**Buscar restaurante:** Esta tarea permite a cualquier usuario, tanto registrado como anónimo, buscar y explorar la lista de restaurantes disponibles en la plataforma. La funcionalidad incluirá opciones de búsqueda para que los usuarios puedan encontrar fácilmente los restaurantes que mejor se ajusten a sus preferencias o ubicación.
 
**Realizar pedido:** Esta es una de las funcionalidades principales para los clientes, que les permite seleccionar un restaurante, añadir productos del menú a su pedido, y confirmar los detalles de entrega y pago. La implementación de esta funcionalidad también incluirá el cálculo automático del costo total.

**Registrar recogida pedido:** Esta funcionalidad está destinada a los repartidores, quienes deberán registrar la recogida de un pedido en el restaurante antes de entregarlo al cliente. Esto permite hacer un seguimiento de cada pedido y verificar que los repartidores cumplan con las instrucciones de entrega.

**Registrar entrega al cliente:** Una vez el repartidor haya entregado el pedido, el usuario marcará el pedido como entregado. La actualización en el sistema facilita la generación de métricas sobre la eficiencia del repartidor y la satisfacción del cliente, además de cerrar el proceso de pedido.

**Solución de errores de seguridad:** Identificar y solucionar problemas de seguridad en la aplicación, como vulnerabilidades en el proceso de autenticación, manejo de sesiones, y validación de datos en los formularios. Esta tarea es fundamental para proteger la información de los usuarios y asegurar un entorno confiable.

**Documentar proyecto:** Documentar en el wiki GitHub los procesos que se llevan a cabo a lo largo de los diferentes Sprints.

**3. In Progress**

Al inicio del sprint, la columna "In Progress" está vacía, pero se espera que las primeras tareas en ser activadas sean las de autenticación y gestión de roles, seguidas de la aplicación de CSS y configuración de la página de inicio.

**4. In Review**

Esta columna también está vacía al inicio del sprint, pero se espera que una vez completadas, las tareas pasen a esta columna para revisión final. Aquí, los desarrolladores y revisores se asegurarán de que cada funcionalidad cumpla con los requisitos antes de su aprobación.

**5. Done**

La columna Done se utiliza para registrar todas las tareas que han sido completadas y aprobadas tras la revisión. Estas tareas han pasado por todas las etapas anteriores y cumplen con los estándares de calidad definidos para el proyecto. La columna "Done" es una referencia visual de los logros alcanzados en el sprint y permite al equipo evaluar su progreso hacia los objetivos generales del proyecto.

## **Funcionalidades Desarrolladas**

Hemos conseguido desarrollar la pagina /home, en la cual hemos implementado un buscador para buscar restaurantes y un apartado de restaurantes destacados, en el cual en este Sprint no esta implementada su función la cual se implementará en el Sprint 2. Además hay un botón de iniciar sesión el cual nos lleva a la página de Login, para que se registren o puedan iniciar sesión Clientes, Repartidores y Restaurantes. 

Cada usuario podrás seleccionar su Rol de registro, y esto le llevará a su respectiva página de regsitro. (Registro cliente, Registro repartidor y Registro restaurante). 
