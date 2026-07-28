# Gestión-de-Identidad

-Descripción del Proyecto:
En el la tarea se muestra las prácticas fundamentales de **Gestión de Identidad** y **Cifrado de Datos**. Se configuró el gestor de contraseñas local con doble factor de autenticación y se creó un contenedor cifrado seguro para resguardar archivos sensibles.

-Paso 1: Bóveda de Identidad (KeePassXC)
* **Herramienta:** KeePassXC.
* **Seguridad:** Se configuró una contraseña maestra basada en una frase robusta y se habilitó la protección adicional mediante un **Archivo Llave (Key File)**.
* **Gestión de Credenciales:** Se registraron 3 credenciales de ejemplo utilizando contraseñas aleatorias generadas por la herramienta (mínimo 16 caracteres, incluyendo números y símbolos).

-Evidencias:
1. **Configuración de Seguridad (Key File):** <img width="1600" height="1200" alt="Panel-Seguridad-Keyfile" src="https://github.com/user-attachments/assets/b9dec3e2-f77d-4bba-beaf-47b1c8a87c2a" />

2. Lista de Credenciales Guardadas: <img width="1600" height="1200" alt="Boveda-Credenciales" src="https://github.com/user-attachments/assets/5e01b3b9-7c78-4e24-8c97-b02c7f4309bf" />

-Paso 2 y 3: Contenedor Cifrado (VeraCrypt)
* **Herramienta:** VeraCrypt.
* **Especificaciones del Volumen:**
  * **Tamaño:** 100 MB.
  * **Algoritmo de cifrado:** AES-256 / SHA-512.
  * **Contraseña:** Frase de paso independiente y robusta.
* **Acción:** Se montó la unidad, se creó el archivo `aprendizaje.txt` con los conceptos clave aprendidos y posteriormente se desmontó el volumen.

-Evidencia:
3. Volumen Montado en Sistema: <img width="1600" height="900" alt="VeraCrypt-montado" src="https://github.com/user-attachments/assets/fcfee750-4542-4ea6-a01d-ca9967a5741f" />

-Aprendizaje:
1. Uso de Key Files: Incrementa la seguridad al requerir algo que "sé" (contraseña) y algo que "tengo" (archivo llave).
2. Entropía en Cifrado: El movimiento aleatorio del ratón genera la aleatoriedad necesaria para claves simétricas sólidas.
3. Aislamiento de Datos: VeraCrypt permite mantener archivos confidenciales completamente protegidos e invisibles cuando no están montados.
