# 🔗 Blockchain Simulator - Python & Flask

Este proyecto es un simulador educativo de **Blockchain** diseñado para visualizar el funcionamiento de una cadena de bloques, la gestión de identidades criptográficas y la validación de transacciones mediante firmas digitales.

---

## 📸 Capturas de Pantalla

| Inicio | Usuarios |
| :---: | :---: |
| ![Inicio](./img/screenshoots/inicio.png) | ![Usuarios](./img/screenshoots/usuarios.png) |

| BlockChain | Transacciones |
| :---: | :---: |
| ![Blockchain](./img/screenshoots/blockChain.png) | ![Transacciones](./img/screenshoots/transacciones.png) |

---

## ✨ Características Principales

* **Criptografía RSA:** Cada usuario generado posee un par de llaves (Pública y Privada) únicas, creadas con la librería `cryptography`.
* **Firmas Digitales:** Las transacciones se firman con la clave privada del emisor para garantizar la autenticidad del mensaje.
* **Verificación de Transacciones:** Herramienta para validar firmas utilizando la clave pública, el valor y el ID del destinatario.
* **Minería de Bloques:**
    * Cada bloque soporta un **máximo de 15 transacciones**.
    * Al cerrarse el bloque, se genera automáticamente el **Merkle Root**, el **Nonce**, el **Proof of Work** y el **Hash Actual**.
* **Seguridad:** Enlazado de bloques mediante el **Hash Anterior**, creando una cadena inmutable.

---

## 🛠️ Stack Tecnológico

* **Backend:** Python 3.x
* **Framework Web:** Flask
* **Criptografía:** `cryptography`, `hashlib`, `base64`
* **Frontend:** HTML5, CSS3 y JavaScript (Vanilla)

---

## ⚙️ Instalación

Para ejecutar este simulador localmente, sigue estos pasos:

1. **Clonar el repositorio:**
```bash
git clone https://github.com/michaelfloresb/simulador_blockchain.git
```

```bash
cd simulador_blockchain.git
```
2. **Instalar las librerías necesarias:**
Asegúrate de tener Python instalado y ejecuta el siguiente comando:

```bash
pip install flask cryptography
```

## 🚀 Ejecutar la aplicación:

```Bash
python server.py
```
Luego abre en tu navegador: http://localhost:5000


## 📋 Requisitos de Python (Librerías)
El proyecto utiliza las siguientes dependencias para su funcionamiento:
1.  **flask:** Para el servidor web y manejo de rutas API.
2. **cryptography**: Para la generación de llaves RSA, firmas digitales y padding.
3. **hashlib**: Para la generación de hashes SHA-256 de los bloques y transacciones.
4. **uuid**: Para la generación de identificadores únicos de usuario.
5. **json, os, base64**: Manejo de datos, codificación de llaves y archivos de sistema.

## 🚀 Flujo del Simulador
**Sección Usuarios:** Crea participantes para generar sus IDs y llaves. Copia la llave privada para firmar y la pública para verificar.

**Sección Transacciones:** Envía valores entre usuarios firmando con la llave privada del emisor. El sistema permite verificar la integridad de la firma antes de procesar.

**Sección Blockchain:** Observa cómo se agrupan las transacciones. Al llegar a la transacción número 15, el bloque se "mina" automáticamente, calculando el Nonce, el Merkle Root y el Proof of Work para asegurar la integridad de la cadena.