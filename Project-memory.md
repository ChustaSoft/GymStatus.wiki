# Memoria del proyecto GymStatus App en Java


Fecha	Concepto	Descripción

## Diciembre 2014:	Modelo de clases  e implementación de Hibernate. Creación del modelo de clases distribuido en 4 paquetes, el .controller, .model, .view y .test.

Se crea una vista simple, el MainView, un controlador que llama a un método de test que introducirá datos de test en todas las tablas para comprobar su correcto funcionamiento y la correcta implementación de Hibernate. El modelo está basado en una interface ExerciseDAO la cual implementarán tanto la capa DAO de Fitness como Cardio, estas a su vez extenderán la clase Observable la cual aprovecharemos para actualizar la vista. El resultado es correcto, sin problemas logramos un funcionamiento estable


Enero 2014 : Creación del panel de Insercion de ejercicio de fitness

Creamos un panel que introducirá un ejercicio, de manera dinámica un Spinner actualizará entre 1 y 5 el número de series para el ejercicio. Observamos un fallo a la hora de ajustar el tamaño de dichos textfields para número de repeticiones, también encontramos un problema si decidimos reducir dicho numero de series


Febrero 2014: Creación del panel de listar ejercicios. Reestructuración del modelo
Observamos que seria más conveniente hacer que la interface ExerciseDAO sea una clase abstracta, extendiendo esta a Observable, de esta manera esta misma se encargaría por si sola de actualizar la vista sin necesidad de reescribir métodos en las clases hijas, además de más facilidad para crear métodos protected que utilizaran las mismas como inicio o cierre de sesión en Hibernate. Cambios polimorfismo. Detectamos pequeñas mejoras realizables aprovechando la interface List, aprovechando para pasar siempre por método dicha interfaz y haciendo el casteo pertinente en la clase que necesite una implementación diferente Creamos dos modelos de tabla diferentes para cada ejercicio, implementamos polimorfismo para implementar una u otra tabla dependiendo del tipo de ejercicio sin cambiar la variable.

Febrero 2014: Cambio modelo Exercise
Descubierto un fallo en el modelo de clases que impedía en la práctica realizar varios seguimientos a un mismo ejercicio. Se corrige mediante la implementación de un nivel mas de herencia para cada tipo de ejercicio, el primer nivel (CardioExercise, FitnessExercise) tan solo salvan nombre y musculo para el caso de Fitness, el resto son manejados por el estado del ejercicio en sí.
