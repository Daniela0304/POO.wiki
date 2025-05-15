# Primer Programa y Repositorio de Git

Durante la práctica se realizaron tres actividades principales: crear un programa en Java, trabajar con Git para el control de versiones, y configurar autenticación con GitHub mediante claves SSH

---
ʚɞ Primer Programa "Hello World" ʚɞ
---

☆ La primera actividad fue la creación de un programa básico en Java: " Hello World". Para ello, se creó una carpeta con el nombre del proyecto, se usó el editor vim para escribir el archivo HelloWorld.java.

![Captura de pantalla 2025-05-14 201624](https://github.com/user-attachments/assets/ae687031-34cf-4b50-a2eb-8155da73aae0)

☆ Se creó un programa simple llamado "Hello World". Este programa imprime el mensaje en consola para verificar la ejecución exitosa.

![Captura de pantalla 2025-05-14 201227](https://github.com/user-attachments/assets/90585002-bc3e-47c8-8e4f-8c249ec6cf4c)

☆ Se utilizó el comando cat para verificar el contenido del archivo, y luego se ejecutó ejecutó con javac HelloWorld.java y con java HelloWorld, lo que mostró exitosamente el mensaje Hello World!!! en la terminal. 

![Captura de pantalla 2025-05-14 201252](https://github.com/user-attachments/assets/f1f195d8-8c24-40e1-a8e3-cc4be07e7cd0)

---
ʚɞ Repositorio de Git ʚɞ
---

☆ La segunda actividad fue la inicialización de un repositorio con Git. Se configuraron los datos del usuario (nombre y correo electrónico).

![Captura de pantalla 2025-05-14 203848](https://github.com/user-attachments/assets/e7fa7c00-2ac2-4053-834b-4936cf518967)

☆ Se ejecutó git init para comenzar un nuevo repositorio.

![image](https://github.com/user-attachments/assets/65887f4a-e027-4b43-80a5-df2298caeb39)

☆ Se hicieron varios commits que guardaban el estado del proyecto en diferentes momentos. Además, se usó un archivo .gitignore para excluir carpetas con información confidencial, como la carpeta llamada Confidencial.

☆  Por ultimo se agregan y guardamn los archivos al repositorio
Agregaste todos los archivos:

git add .

Primer commit:
git commit -m "Guardar Programa_01"

![image](https://github.com/user-attachments/assets/2104cdbe-315c-4832-b969-93ba08b2c4f0)

---
ʚɞ Generar la clave SSH ʚɞ
---

☆ Se utilizó el siguiente comando para generar claves con el algoritmo ed25519, añadiendo un comentario con el correo institucional:

![image](https://github.com/user-attachments/assets/5bada6bf-45b1-4f36-ad79-e92b8565065a)

☆ Para gestionar automáticamente la clave privada sin tener que escribir la contraseña cada vez, se inició el agente SSH con el siguiente comando:

![image](https://github.com/user-attachments/assets/e6e57728-d2f9-449c-aee7-738684a41b84)

☆ Luego, se agregó la clave privada generada al agente SSH con el siguiente comando:

![image](https://github.com/user-attachments/assets/ddefa6a1-866e-42c0-9793-a485ac4c008c)

☆ Por ultimo, después de generar la clave se agrega al ssh-agent, se utilizó el contenido del archivo id_ed25519.pub para registrarla en GitHub como un método de autenticación seguro.

![image](https://github.com/user-attachments/assets/ea411222-4b23-4d71-afa5-70f9fddf98b0)









