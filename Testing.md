En esta página se detallan las clases de equivalencia, los valores máximos y mínimos y la conjetura de errores a tener en cuenta para realizar los Tests de cada una de las clases del código que se ven a continuación:

![image](https://github.com/user-attachments/assets/2c792b26-9508-421f-90fa-179995e89132)

# 1. GestorClientes

## 1.1 buscarRestaurantes
### Clases de Equivalencia
- **Código postal válido y restaurantes encontrados.**
- **Código postal válido pero sin restaurantes asociados.**
- **Código postal inválido (formato incorrecto o nulo).**

### Valores Máximos
- **Longitud máxima del código postal** según el sistema (por ejemplo, 10 caracteres).

### Conjeturas de Errores
- **Código postal vacío o nulo** genera excepciones.
- **Base de datos no responde** o lista de restaurantes es nula.

---

## 1.2 agregarFavorito y eliminarFavorito
### Clases de Equivalencia
- **ID de restaurante válido.**
- **ID de restaurante inválido (no existe o formato incorrecto).**

### Valores Máximos
- **ID de restaurante** en el rango máximo permitido por la base de datos.

### Conjeturas de Errores
- **Operaciones con IDs inexistentes** generan errores no manejados.
- **Duplicados en favoritos** o errores al eliminarlos.

---

## 1.3 listarFavoritos
### Clases de Equivalencia
- **Usuario con favoritos.**
- **Usuario sin favoritos.**

### Conjeturas de Errores
- **Usuario no autenticado.**
- **Error en la capa de acceso a datos.**

---

## 1.4 obtenerRestaurante
### Clases de Equivalencia
- **ID de restaurante válido.**
- **ID de restaurante inválido.**

### Valores Máximos
- **ID dentro del rango máximo permitido.**

### Conjeturas de Errores
- **Restaurante no encontrado** o acceso no autorizado.

---

## 1.5 obtenerPedidosEnCurso
### Clases de Equivalencia
- **Cliente con pedidos en curso.**
- **Cliente sin pedidos en curso.**

### Conjeturas de Errores
- **Error al buscar pedidos.**
- **Pedido con información incompleta.**

---

## 1.6 confirmarRecepcion
### Clases de Equivalencia
- **Pedido existente** en estado válido para cambiar a entregado.
- **Pedido inexistente** o en estado no válido.

### Conjeturas de Errores
- **Pedido no encontrado** genera errores.
- **Problemas al actualizar la base de datos.**

---

## 1.7 obtenerPedidosAnteriores
### Clases de Equivalencia
- **Cliente con pedidos anteriores.**
- **Cliente sin pedidos anteriores.**

### Conjeturas de Errores
- **Error en la base de datos.**
- **Información incompleta de pedidos.**

---

## 1.8 valorarPedido
### Clases de Equivalencia
- **Pedido y servicio de entrega válidos.**
- **Pedido no encontrado** o sin servicio de entrega asociado.

### Conjeturas de Errores
- **Valoración fuera del rango esperado.**
- **Pedido en estado no válido** para valoración.

---

## 1.9 guardarDireccion
### Clases de Equivalencia
- **Cliente válido con dirección válida.**
- **Cliente inexistente.**

### Conjeturas de Errores
- **Dirección con datos incompletos** genera errores al guardar.

---

## 1.10 listarDirecciones
### Clases de Equivalencia
- **Cliente con direcciones.**
- **Cliente sin direcciones.**

### Conjeturas de Errores
- **Cliente no autenticado.**

# 2. GestorLogin

## 2.1 autenticar
### Clases de Equivalencia
- **Usuario existe:**
  - Contraseña correcta.
  - Contraseña incorrecta.
- **Usuario no existe.**

### Valores Máximos y Mínimos
- **Usuario:**
  - Longitud mínima del nombre de usuario: 1 carácter.
  - Longitud máxima del nombre de usuario: depende del sistema, comúnmente 255 caracteres.
- **Contraseña:**
  - Longitud mínima de contraseña: 1 carácter.
  - Longitud máxima de contraseña: 255 caracteres.

### Conjeturas de Errores
- **Usuario duplicado** genera un fallo al intentar registro.
- **Nombres de usuario o contraseñas con caracteres especiales** no son manejados correctamente.
- **Contraseñas sin cifrar almacenadas accidentalmente** (verificar hash).
- **Errores al trabajar con datos nulos o vacíos.**
- **Errores de acceso a base de datos** (conexiones perdidas, tablas inexistentes).

## 2.2 registrar
### Clases de Equivalencia
- **Usuario no existe:**
  - Contraseña válida.
  - Rol válido.
- **Usuario ya existe.**

### Valores Máximos y Mínimos
- **Usuario:**
  - Longitud mínima del nombre de usuario: 1 carácter.
  - Longitud máxima del nombre de usuario: depende del sistema, comúnmente 255 caracteres.
- **Contraseña:**
  - Longitud mínima de contraseña: 1 carácter.
  - Longitud máxima de contraseña: 255 caracteres.

### Conjeturas de Errores
- **Usuario duplicado** genera un fallo al intentar registro.
- **Nombres de usuario o contraseñas con caracteres especiales** no son manejados correctamente.
- **Errores al trabajar con datos nulos o vacíos.**

## 2.3 registrarCliente, registrarRepartidor, registrarRestaurante
### Clases de Equivalencia
- **Usuario no existe:**
  - Datos adicionales válidos (nombre, apellidos, dirección, etc.).
  - Datos adicionales inválidos (valores nulos o vacíos).
- **Usuario ya existe.**

### Valores Máximos y Mínimos
- **Datos adicionales:**
  - Nombre, apellidos, dirección: Longitud mínima 1 carácter, longitud máxima 255 caracteres.

### Conjeturas de Errores
- **Errores al trabajar con datos nulos o vacíos.**
- **Errores de acceso a base de datos.**

# 3. GestorPedidos

## 3.1 realizarPedido
### Clases de Equivalencia
- **ID de restaurante válido.**
- **ID de restaurante no válido.**
- **Carrito vacío vs. carrito no vacío.**

### Valores Límites
- Restaurante con 0, 1 o múltiples cartas de menú.

### Conjeturas de Errores
- **ID de restaurante no encontrado** genera error.
- **NullPointerException** si algún dato no está inicializado correctamente.
- **Error al sumar precios** si algún plato tiene precio null o valores no válidos.

## 3.2 agregarAlCarrito
### Clases de Equivalencia
- **Menú existente vs. menú no existente.**
- **Carrito previamente lleno vs. vacío.**

### Valores Límites
- Menú con 0, 1 o múltiples ítems.
- Repetidos: agregar el mismo menú varias veces.

### Conjeturas de Errores
- **Manejo de IDs de menú** no existentes o nulos.
- **Error** si se envía una estructura JSON incorrecta o incompleta.

## 3.3 eliminarDelCarrito
### Clases de Equivalencia
- **Ítem presente en el carrito vs. ítem no presente.**

### Valores Límites
- Carrito vacío al eliminar.
- Intentar eliminar con un ID no existente.

### Conjeturas de Errores
- **Fallos si el carrito está vacío** o si el ítem a eliminar no está presente.

## 3.4 limpiarCarrito
### Clases de Equivalencia
- **Carrito lleno vs. vacío.**

### Valores Límites
- Carrito con un único ítem vs. múltiples ítems.

### Conjeturas de Errores
- Verificar que la operación **no produce inconsistencias** si se llama varias veces seguidas.

## 3.5 confirmarPedido
### Clases de Equivalencia
- **Cliente registrado vs. cliente no registrado.**
- **Dirección válida vs. inválida.**
- **Método de pago válido vs. inválido.**

### Valores Límites
- Pedidos con 0, 1 o múltiples ítems.
- Direcciones inexistentes o duplicadas.

### Conjeturas de Errores
- **NullPointerException** si falta algún campo requerido.
- **Error** si el cliente no está autenticado.
- **Fallo al registrar un pedido** por restricciones de la base de datos.

## 3.6 obtenerPedidosPagados
### Clases de Equivalencia
- **Pedidos con o sin servicio de entrega asociado.**
- **Cliente con 0, 1 o múltiples pedidos pagados.**

### Valores Límites
- Servicio de entrega con y sin dirección asociada.

### Conjeturas de Errores
- **Problemas con pedidos sin dirección asociada.**
- **Error al procesar pedidos** sin un cliente válido.

## 3.7 obtenerPedidosAsignados
### Clases de Equivalencia
- **Repartidor con pedidos asignados vs. sin pedidos.**
- **Pedidos en diferentes estados** (ej. asignado, entregado, en proceso).

### Valores Límites
- Repartidor sin registro o sin sesión iniciada.
- Pedido con dirección null o incompleta.

### Conjeturas de Errores
- **Error si el repartidor no tiene acceso al sistema.**
- **Error si un pedido no tiene datos completos.**

# 4. GestorRepartos

## 4.1 autoasignarPedido
### Clases de Equivalencia
1. **Pedido válido (Estado PAGADO):**
   - Pedido existe y está en estado PAGADO.
2. **Pedido no disponible:**
   - Pedido existe pero no está en estado PAGADO.
3. **Pedido no encontrado:**
   - Pedido no existe en la base de datos.
4. **Repartidor válido:**
   - Repartidor está autenticado y registrado en el sistema.
5. **Repartidor no encontrado:**
   - Repartidor autenticado no está registrado.
6. **Error inesperado:**
   - Excepción durante el proceso.

### Valores Límites
- Pedido con el **ID más bajo posible** (1).
- Pedido con un **ID muy alto o inexistente**.

### Conjeturas de Errores
- **Excepción al acceder a la base de datos** (DAO).
- **Pedido ya asignado previamente.**
- Pedido con **dependencias nulas** (como dirección o repartidor).

## 4.2 obtenerPedidosAsignados
### Clases de Equivalencia
1. **Repartidor válido:**
   - El repartidor está autenticado y tiene pedidos asignados.
2. **Repartidor válido sin pedidos:**
   - El repartidor está autenticado pero no tiene pedidos asignados.
3. **Repartidor no encontrado:**
   - Repartidor autenticado no está registrado.

### Valores Límites
- Repartidor con 0 pedidos asignados.
- Repartidor con múltiples pedidos asignados.

### Conjeturas de Errores
- Pedido asignado con **información incompleta** (sin dirección).
- **Repartidor no autenticado.**

## 4.3 obtenerPerfilRepartidor
### Clases de Equivalencia
1. **Repartidor válido:**
   - Repartidor autenticado y con perfil completo.
2. **Repartidor no encontrado:**
   - Repartidor autenticado no está registrado.

### Valores Límites
- Repartidor con valores límite en sus **datos personales** (nombre más corto, valoraciones extremas).

### Conjeturas de Errores
- **Repartidor con datos incompletos.**
- **Repartidor no autenticado.**


