En esta página se detallan las clases de equivalencia, los valores máximos y mínimos y la conjetura de errores a tener en cuenta para realizar los Tests de cada una de las clases del código que se ven a continuación:

![image](https://github.com/user-attachments/assets/2c792b26-9508-421f-90fa-179995e89132)

**GestorClientes:**

Métodos a analizar:
1.	buscarRestaurantes
o	Clases de equivalencia:
	Código postal válido y restaurantes encontrados.
	Código postal válido pero sin restaurantes asociados.
	Código postal inválido (formato incorrecto o nulo).
o	Valores máximos:
	Longitud máxima del código postal según el sistema (por ejemplo, 10 caracteres).
o	Conjeturas de errores:
	Código postal vacío o nulo genera excepciones.
	Base de datos no responde o lista de restaurantes es nula.
2.	agregarFavorito y eliminarFavorito
o	Clases de equivalencia:
	ID de restaurante válido.
	ID de restaurante inválido (no existe o formato incorrecto).
o	Valores máximos:
	ID de restaurante en el rango máximo permitido por la base de datos.
o	Conjeturas de errores:
	Operaciones con IDs inexistentes generan errores no manejados.
	Duplicados en favoritos o errores al eliminarlos.
3.	listarFavoritos
o	Clases de equivalencia:
	Usuario con favoritos.
	Usuario sin favoritos.
o	Conjeturas de errores:
	Usuario no autenticado.
	Error en la capa de acceso a datos.
4.	obtenerRestaurante
o	Clases de equivalencia:
	ID de restaurante válido.
	ID de restaurante inválido.
o	Valores máximos:
	ID dentro del rango máximo permitido.
o	Conjeturas de errores:
	Restaurante no encontrado o acceso no autorizado.
5.	obtenerPedidosEnCurso
o	Clases de equivalencia:
	Cliente con pedidos en curso.
	Cliente sin pedidos en curso.
o	Conjeturas de errores:
	Error al buscar pedidos.
	Pedido con información incompleta.
6.	confirmarRecepcion
o	Clases de equivalencia:
	Pedido existente en estado válido para cambiar a entregado.
	Pedido inexistente o en estado no válido.
o	Conjeturas de errores:
	Pedido no encontrado genera errores.
	Problemas al actualizar la base de datos.
7.	obtenerPedidosAnteriores
o	Clases de equivalencia:
	Cliente con pedidos anteriores.
	Cliente sin pedidos anteriores.
o	Conjeturas de errores:
	Error en la base de datos.
	Información incompleta de pedidos.
8.	valorarPedido
o	Clases de equivalencia:
	Pedido y servicio de entrega válidos.
	Pedido no encontrado o sin servicio de entrega asociado.
o	Conjeturas de errores:
	Valoración fuera del rango esperado.
	Pedido en estado no válido para valoración.
9.	guardarDireccion
o	Clases de equivalencia:
	Cliente válido con dirección válida.
	Cliente inexistente.
o	Conjeturas de errores:
	Dirección con datos incompletos genera errores al guardar.
10.	listarDirecciones
o	Clases de equivalencia:
	Cliente con direcciones.
	Cliente sin direcciones.
o	Conjeturas de errores:
	Cliente no autenticado.
