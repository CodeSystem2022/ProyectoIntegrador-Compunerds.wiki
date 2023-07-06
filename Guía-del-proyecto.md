
**Este manual tiene como objetivo proporcionar instrucciones para utilizar el proyecto To-Do desarrollado por el equipo CompuNerds.**

## Primeros pasos

Para comenzar, es necesario ejecutar el servidor para poner en marcha el proyecto. Sigue estos pasos:
<ol> 
   <li>Abre la consola o terminal de tu sistema operativo. </li>
   <li>Asegúrate de estar ubicado en la carpeta del repositorio del proyecto. Puedes verificarlo buscando el archivo <img width="85" alt="manage" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/345e85ec-5b8c-4849-82e9-8f9c9ae8f917">.</li>
   <li>Una vez confirmada la ubicación correcta, ejecuta el comando correspondiente para iniciar el servidor. </li>
</ol>

<div align="center">
<img width="700" alt="carpetaRepositorio" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/9b1053cf-c117-4fcf-990e-682effa37b81"> 
</div>
<br>

Una vez asegurado de que estás en la carpeta correcta en la consola, debes ejecutar el siguiente comando: <img width="180" alt="pythonManageRunserver" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/c5f698e4-f10e-4c36-a547-d10864580ec9">, como se muestra en la siguiente imagen. Al presionar Enter, deberás esperar unos segundos para que el servidor se inicie y se ejecute correctamente.


<div align="center">
<img width="700" alt="comando" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/cc689523-f180-4551-a477-ea8c7eacc51c">
</div>
<br>

Si no se produce ningún error, se mostrará la ruta del servidor como <img width="170" alt="rutaDelServidor" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/b00ff46a-3e9b-420e-8afb-13678776c670">. Debes copiar y pegar esta dirección en el navegador de tu elección. Es importante agregar la palabra "login" al final de la URL de esta forma: http://127.0.0.1:8000/login/. Lo que se mostrará en la pantalla es el formulario de inicio de sesión de la web.

<div align="center">
<img width="450" alt="login" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/d2c3953f-331a-4cd5-b241-96cf6ae73ea9">
</div>
<br>

## Registro usuario

Para acceder a esta pantalla, haz clic en el enlace <img width="80" alt="botonRegistrarse" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/7fc8b4b9-f5c6-4f93-8c2f-1be40410f017">. A continuación, la pantalla cambiará y se mostrará un formulario de registro donde se te pedirá que ingreses un nombre de usuario, una contraseña y repitas la contraseña para confirmarla. También tendrás la opción de acceder al inicio de sesión si ya tienes una cuenta, a través del botón <img width="150" alt="botonEntrarMiCuenta" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/d324d296-e0e9-4f51-958b-a4fd42242a60">. Una vez que hayas completado el formulario, haz clic en <img width="65" alt="botonRegister" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/35a9e114-fea0-40b6-8b0f-1c290c94221e"> para finalizar el proceso de registro del nuevo usuario.

<div align="center">
<img width="450" alt="registro" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/f62a6b5b-6e22-4409-943e-35f34eca7769">
</div>
<br>

Durante el proceso de registro, el sistema cuenta con validaciones para garantizar un registro óptimo. A continuación, se muestran dos ejemplos de validaciones:

<div align="center">
<img width="450" alt="validacionRegistro1" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/289c29dc-209d-4b1f-ad23-9cf9d8f47c34">
</div>
<div align="center">
<img width="450" alt="validacionRegistro2" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/b48df372-33b5-4485-805a-c8d00ff6f34d">
</div>
<br>
Estas validaciones se implementan para garantizar la integridad y seguridad de los datos de los usuarios durante el proceso de registro.
<br>

## Login usuario

En la pantalla de inicio de sesión, se te solicitará ingresar tu nombre de usuario y contraseña correspondientes a una cuenta ya registrada. Una vez ingresados estos datos, deberás hacer clic en el botón <img width="50" alt="botonLogin" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/42a364b2-517f-46e8-90ec-9f9eaf7667d0"> para acceder a tu cuenta.
</div>
<div align="center">
<img width="450" alt="formLogin" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/fc7ec41a-b1d3-490d-bd7b-d2bd978945d9">
</div>
<br>

Al igual que en el formulario de registro, el proceso de inicio de sesión también cuenta con un sistema de validación. Si los datos ingresados no coinciden con los registros almacenados en la base de datos, se mostrará un mensaje de error indicando que los datos son incorrectos.

<div align="center">
<img width="450" alt="validacionLogin" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/89b9fc70-57d3-412c-b565-fbecc6eb0c31">
</div>
<br>

## Tareas

Una vez que hayas iniciado sesión, serás redirigido a la pantalla principal, donde se mostrarán todas las tareas agregadas por el usuario. Esta pantalla principal contiene diferentes elementos:
<ol>
  <li>Área rosa:
    <ul>
      <li>Un botón para cerrar sesión, que permite al usuario finalizar su sesión actual.</li>
      <li>El nombre del usuario que ha iniciado sesión, que se muestra para identificar la cuenta activa.</li>
      <li>Un contador que muestra el número de tareas incompletas, lo que proporciona una visión rápida del progreso.</li>
    </ul>
  </li>
  <li>Área blanca:
    <ul>
      <li>Un campo de búsqueda, que permite al usuario buscar tareas específicas por su título o contenido.</li>
      <li>Una lista de todas las tareas creadas por el usuario, que se presentan en orden cronológico o según la configuración seleccionada.</li>
    </ul>
  </li>
</ol>

En esta área, el usuario puede visualizar todas sus tareas y realizar acciones adicionales, como marcar una tarea como completada, editar el contenido de una tarea existente o eliminar una tarea de la lista.

Esta pantalla principal brinda una visión general de todas las tareas del usuario y facilita la gestión y organización eficiente de las mismas.

<div align="center">
<img width="450" alt="estructuraTarea" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/04522616-bef6-4f1a-a92f-3b96f9a6d0dc">
</div>
<br>

### Crear tarea

Para crear una nueva tarea, simplemente pulsa el botón <img width="125" alt="botnonCrearTarea" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/8fd3584e-d785-4430-9631-59272ade8e71"> o el símbolo <img width="25" alt="botonMas" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/086ed56d-3f10-4c14-9550-a7a436252be3"> en la pantalla principal. Esto abrirá una nueva pantalla con un formulario donde podrás ingresar los detalles de la tarea.

En el formulario, podrás escribir el título de la tarea, el cual será visible en la pantalla principal, y añadir una descripción si deseas proporcionar más información sobre la tarea. Además, encontrarás un checklist donde podrás marcar si la tarea está completa o incompleta. <img width="135" alt="checklists" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/773805a6-9efd-4b5c-819d-014a30531ab0">

Una vez que hayas completado el formulario, simplemente presiona el botón <img width="65" alt="botonSubmit" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/b7d721cd-a400-4813-9be6-ae5a120a2f14"> o una opción similar para finalizar la creación de la tarea. La tarea se agregará a la lista de tareas existente y estará visible en la pantalla principal.

<div align="center">
<img width="450" alt="formTarea" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/456a9ad3-d6cd-4100-906d-9fd113208d10">
</div>
<br>

Una vez que hayas creado las tareas, la pantalla principal mostrará las tareas de la siguiente manera:

* Las tareas incompletas se mostrarán en la parte superior de la lista. Cada tarea estará representada por un círculo de color gris.

* Las tareas completas se mostrarán en la parte inferior de la lista. Estas tareas tendrán un círculo de color negro y el título de la tarea estará tachado.

Esta disposición te permite visualizar claramente las tareas que aún están pendientes de completar en la parte superior, mientras que las tareas ya completadas se encontrarán en la parte inferior, ayudándote a mantener un seguimiento de tu progreso y organización.
<br>

<div align="center">
<img width="450" alt="formTareaCompletada" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/e60d0158-4e1f-4ea6-8329-17429159eba3">
</div>
<br>

### Eliminar tarea
Para borrar una tarea, basta con hacer clic en la <img width="25" alt="botonX" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/40014551-035b-45d7-8573-324c35f256a4"> que se encuentra a la derecha de cada tarea. Una vez que hagas clic en ella, aparecerá una pantalla de confirmación. Si decides continuar, al presionar el botón <img width="65" alt="botonEliminar" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/254a5eb8-c4a4-404a-9cfb-7b25390e48e4">, la tarea seleccionada se eliminará tanto de la lista como de la base de datos.

<div align="center">
<img width="450" alt="validacionEliminar" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/0fd80743-260e-40a2-9c8b-88a8d0e56a0e">
</div>
<br>

### Editar tarea

Para editar una tarea, solo haz clic en el título de la tarea que deseas editar. Esto te llevará a la misma pantalla de la tarea, donde podrás modificar tanto el título como la descripción. También tendrás la opción de marcar la tarea como completa. Una vez que hayas realizado los cambios deseados, simplemente presiona el botón <img width="65" alt="botonSubmit" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/b7d721cd-a400-4813-9be6-ae5a120a2f14"> para guardarlos. Los cambios se actualizarán automáticamente en la lista de tareas.

<div align="center">
<img width="450" alt="formEditarTarea" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/32d58002-dff9-474f-ac95-ad5b50dca7dd">
</div>
<br>

### Buscador

El buscador opera ingresando la primera palabra del título de una tarea. A medida que se agregan más palabras, el buscador se vuelve más preciso para encontrar la tarea específica. Presiona el botón <img width="65" alt="botonSearch" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/f74638df-d2cb-4c56-93fa-6200a472fae1"> para iniciar la búsqueda.

<div align="center">
<img width="450" alt="filtrado" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/9fa7f0b6-21ca-404a-808a-755e87ed7982">
</div>
<br>
<br>

Gracias por utilizar esta guía de usuario. Esperamos que te haya sido útil y que te haya brindado una visión clara y completa de las funcionalidades del proyecto. Si tienes alguna pregunta adicional o necesitas ayuda adicional, no dudes en contactarnos. ¡Te deseamos mucho éxito en tu experiencia con el proyecto To-Do!

<br>
