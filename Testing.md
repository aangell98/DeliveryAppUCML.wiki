En esta página se detallan las clases de equivalencia, los valores máximos y mínimos y la conjetura de errores a tener en cuenta para realizar los Tests de cada una de las clases del código que se ven a continuación:

![image](https://github.com/user-attachments/assets/2c792b26-9508-421f-90fa-179995e89132)

**GestorClientes:**

Métodos a analizar:
## 1. buscarRestaurantes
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

## 2. agregarFavorito y eliminarFavorito
### Clases de Equivalencia
- **ID de restaurante válido.**
- **ID de restaurante inválido (no existe o formato incorrecto).**

### Valores Máximos
- **ID de restaurante** en el rango máximo permitido por la base de datos.

### Conjeturas de Errores
- **Operaciones con IDs inexistentes** generan errores no manejados.
- **Duplicados en favoritos** o errores al eliminarlos.

---

## 3. listarFavoritos
### Clases de Equivalencia
- **Usuario con favoritos.**
- **Usuario sin favoritos.**

### Conjeturas de Errores
- **Usuario no autenticado.**
- **Error en la capa de acceso a datos.**

---

## 4. obtenerRestaurante
### Clases de Equivalencia
- **ID de restaurante válido.**
- **ID de restaurante inválido.**

### Valores Máximos
- **ID dentro del rango máximo permitido.**

### Conjeturas de Errores
- **Restaurante no encontrado** o acceso no autorizado.

---

## 5. obtenerPedidosEnCurso
### Clases de Equivalencia
- **Cliente con pedidos en curso.**
- **Cliente sin pedidos en curso.**

### Conjeturas de Errores
- **Error al buscar pedidos.**
- **Pedido con información incompleta.**

---

## 6. confirmarRecepcion
### Clases de Equivalencia
- **Pedido existente** en estado válido para cambiar a entregado.
- **Pedido inexistente** o en estado no válido.

### Conjeturas de Errores
- **Pedido no encontrado** genera errores.
- **Problemas al actualizar la base de datos.**

---

## 7. obtenerPedidosAnteriores
### Clases de Equivalencia
- **Cliente con pedidos anteriores.**
- **Cliente sin pedidos anteriores.**

### Conjeturas de Errores
- **Error en la base de datos.**
- **Información incompleta de pedidos.**

---

## 8. valorarPedido
### Clases de Equivalencia
- **Pedido y servicio de entrega válidos.**
- **Pedido no encontrado** o sin servicio de entrega asociado.

### Conjeturas de Errores
- **Valoración fuera del rango esperado.**
- **Pedido en estado no válido** para valoración.

---

## 9. guardarDireccion
### Clases de Equivalencia
- **Cliente válido con dirección válida.**
- **Cliente inexistente.**

### Conjeturas de Errores
- **Dirección con datos incompletos** genera errores al guardar.

---

## 10. listarDirecciones
### Clases de Equivalencia
- **Cliente con direcciones.**
- **Cliente sin direcciones.**

### Conjeturas de Errores
- **Cliente no autenticado.**
