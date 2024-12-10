## **Inicio del Sprint 4**
![image](https://github.com/user-attachments/assets/2947ffe8-6fb9-4972-8802-5fa7b2584de1)
## **Fin del Sprint 4**
![image](https://github.com/user-attachments/assets/3471d35f-7189-4060-bb67-4e247917f414)

## **Sprint 4: Objetivos y Planificación**

### **Duración:**  
Una semana

### **Objetivo del Sprint:** 
En este sprint, los principales objetivos se centran en la mejora continua de la calidad del código y en la preparación para el lanzamiento de una nueva versión del sistema. Las tareas incluyen arreglos en áreas clave como la responsabilidad, la intencionalidad y la adaptabilidad del código, con el fin de garantizar que el sistema sea más limpio y eficiente. Además, se está llevando a cabo el proceso de pasar la versión 1.1.0 a producción, lo que implica asegurar que todas las funcionalidades estén listas y correctamente probadas antes del lanzamiento. También se ha incluido una tarea de pruebas (Testing), que tiene como objetivo verificar que las modificaciones realizadas no afecten el rendimiento del sistema y asegurar su correcta funcionalidad. Finalmente, está previsto lanzar la versión 1.1.0 una vez completados los arreglos y pruebas necesarias.

## **Funcionalidades Desarrolladas**
Durante este sprint, se lograron desarrollar varias funcionalidades importantes que mejoran la calidad y el rendimiento del sistema. Se realizaron ajustes en el código para mejorar su responsabilidad, intencionalidad y adaptabilidad, asegurando que el sistema sea más fácil de mantener y escalar. Además, se completó el proceso de pruebas (Testing) para garantizar que las modificaciones no afectaran negativamente el funcionamiento general del sistema.

En paralelo, se avanzó en el paso a producción de la versión v1.1.0, asegurando que todas las mejoras estuvieran implementadas y listas para ser desplegadas. Este proceso incluye la validación y verificación final de las nuevas funcionalidades antes del lanzamiento. Finalmente, se preparó la lanzamiento de la versión v1.1.0, que incluye todas las mejoras y correcciones realizadas durante el sprint, asegurando un sistema más robusto y confiable.

## **Observaciones**
Uso de constantes: Definir constantes para valores repetidos para evitar la repetición y facilitar el mantenimiento.
Métodos auxiliares: Crear métodos auxiliares para configurar objetos comunes como Restaurante, ItemMenu, etc., para reducir la duplicación de código.

![image](https://github.com/user-attachments/assets/3471d35f-7189-4060-bb67-4e247917f414)

Errores @Autowired: @AutoWired es un mecanismo de inyección de dependencias automática proporcionado por Spring. Con este, Spring gestiona la creación e inyección de las dependencias necesarias en los atributos, constructores o métodos de la clase. Aunque fuera de proyectos que usen Spring esta lógica es incorrecta, para nuestro servicio si es valida por tanto todos estos errores, en nuestro servicio en concreto, no lo son.

![image](https://github.com/user-attachments/assets/bcb3b33b-1a04-463e-885a-a33d0071bf2e)
No es necesario implementar seguridad anti-injection ya que es un entorno simulado
