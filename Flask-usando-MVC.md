A continuacion se explicara como se uso Flask implementado con un patrón MVC básico: <br>
**1. Modelo:** (No se usó base de datos ni modelos en este ejemplo simple) <br>
**2. Vista:** Plantillas HTML ubicadas en la carpeta templates/ <br>
![image](https://github.com/user-attachments/assets/e86a6252-349f-441d-a8c7-6bdfb5c7b21a) <br>
**3. Controlador:** Rutas y lógica en routes.py <br>
![image](https://github.com/user-attachments/assets/aa31777a-eca9-4fa2-9ae7-31df9572019c) <br>

# Funcionamiento
**1. Inicio de la app:** Se ejecuta el archivo `run.py`, que levanta un servidor local con Flask. <br>
**2. Controlador (`routes.py`):** Define la ruta principal / que acepta métodos GET y POST.
* Si es GET, muestra el formulario para ingresar el nombre.
* Si es POST, recoge el nombre enviado desde el formulario.

**3. Vista (hello.html):**
* Muestra un saludo personalizado con el nombre recibido (o "Invitado" si no se pasa nombre). <br>
![image](https://github.com/user-attachments/assets/806123fe-2c49-4356-8395-3f559ceba6d5) <br>
*Contiene un formulario para ingresar y enviar el nombre mediante POST.

**4. Interacción:**
* Usuario ingresa nombre y envía formulario. <br>
![image](https://github.com/user-attachments/assets/2d7f2044-7ac8-4fa0-b2fa-765baffc2368) <br>
* La app procesa el dato y vuelve a mostrar la página con saludo actualizado. <br>
![image](https://github.com/user-attachments/assets/a97d9b1f-da65-40a4-b462-b99a8b3c80fb)
