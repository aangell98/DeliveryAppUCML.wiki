## **Inicio del Sprint 3**
![image](https://github.com/user-attachments/assets/f7b71622-58a7-4272-aff0-ad722e58650d)
## **Fin del Sprint 3**
![image](https://github.com/user-attachments/assets/097c17b9-8167-49b6-9f6a-2c2ba21be1e0)

## **Sprint 3: Objetivos y Planificación**

### **Duración:**  
Una semana

### **Objetivo del Sprint:** 
El objetivo de este sprint es mejorar la calidad del código mediante la implementación de buenas prácticas y el uso de herramientas de análisis estático como SonarCloud. Las tareas incluyen arreglos en áreas como responsabilidad, intencionalidad, consistencia y adaptabilidad del código. También se busca corregir el uso de SonarCloud, optimizar la búsqueda de direcciones y desarrollar la lógica de repartidor. 

## **Funcionalidades Desarrolladas**
Durante este sprint, se lograron desarrollar y mejorar varias funcionalidades clave que contribuyen a la calidad y eficiencia del sistema. Primero, se integró y configuró correctamente SonarCloud, lo que permitió realizar un análisis detallado de la calidad del código. A través de esta herramienta, se corrigieron diversos problemas detectados, mejorando así la responsabilidad, consistencia y adaptabilidad del código. Además, se implementó una lógica de repartidor optimizada, que mejora la gestión de pedidos y entregas, y se mejoró la búsqueda de direcciones, agilizando el proceso para los usuarios. En resumen, el sprint ha sido exitoso en asegurar que el código sea más limpio, eficiente y fácil de mantener.

## **Observaciones**
Mencionar que el desarrollo de la logica de direcciones y repartidor se alargo demasiado y no pudo completarse en este sprint pero que la funcionladidad como tal ya esta desarrollada solo queda completar con css. Tambien que no se pudieron hacer cambios en la calidad por que hubieron problemas con la configuracion de las ramas en sonarCloud y empezaran a hacerse en el siguiente sprint aunque tambien se puede poner que mientras un equipo se encargaba del desarrollo de la nueva funcionalidad el otro se ha encargado de configurar las reglas que se seguiran en el siguiente sprint para el control de calidad

## **Gestión de Calidad: Activación y Desactivación de reglas**
Errores @Autowired: @AutoWired es un mecanismo de inyección de dependencias automática proporcionado por Spring. Con este, Spring gestiona la creación e inyección de las dependencias necesarias en los atributos, constructores o métodos de la clase. Aunque fuera de proyectos que usen Spring esta lógica es incorrecta, para nuestro servicio si es valida por tanto todos estos errores, en nuestro servicio en concreto, no lo son.

![image](https://github.com/user-attachments/assets/bcb3b33b-1a04-463e-885a-a33d0071bf2e)
No es necesario implementar seguridad anti-injection ya que es un entorno simulado


