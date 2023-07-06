
**Esta guía tiene como objetivo proporcionar instrucciones para utilizar el proyecto To-Do desarrollado por el equipo CompuNerds.**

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

Para acceder a esta pantalla, haz clic en el enlace <img width="80" alt="botonRegistrarse" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/7fc8b4b9-f5c6-4f93-8c2f-1be40410f017">. A continuación, la pantalla cambiará y se mostrará un formulario de registro donde se te pedirá que ingreses un nombre de usuario, una contraseña y repitas la contraseña para confirmarla. También tendrás la opción de acceder al inicio de sesión si ya tienes una cuenta, a través del botón <img width="150" alt="botonEntrarMiCuenta" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/d324d296-e0e9-4f51-958b-a4fd42242a60">. Una vez que hayas completado el formulario, haz clic en <img width="80" alt="botonRegister" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/35a9e114-fea0-40b6-8b0f-1c290c94221e"> para finalizar el proceso de registro del nuevo usuario.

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

En la pantalla de inicio de sesión, se te solicitará ingresar tu nombre de usuario y contraseña correspondientes a una cuenta ya registrada. Una vez ingresados estos datos, deberás hacer clic en el botón <img width="65" alt="botonLogin" src="https://github.com/CodeSystem2022/ProyectoIntegrador-Compunerds/assets/96992783/42a364b2-517f-46e8-90ec-9f9eaf7667d0"> para acceder a tu cuenta.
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

### Crear tarea
### Eliminar tarea
## Editar tarea
## Buscador