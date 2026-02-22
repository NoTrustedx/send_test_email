# 📧 Script de Envío de Correo con Adjunto Malicioso (Simulación de Phishing)

Este script en Python está diseñado para simular un ataque de spear phishing en un entorno controlado, enviando un correo electrónico con un archivo PDF malicioso adjunto. El objetivo es concienciar sobre los riesgos de abrir adjuntos de fuentes no confiables y demostrar cómo un atacante podría distribuir malware a través del correo electrónico.

> ⚠️ Advertencia
Este script es únicamente para fines educativos y de pruebas de seguridad en entornos autorizados. No lo utilices contra sistemas sin permiso explícito. El uso indebido puede ser ilegal.

## 🎯 Propósito
* Enviar un correo electrónico fraudulento (spoofeado) que simula ser de Recursos Humanos.
* Adjuntar un PDF malicioso (por ejemplo, el generado con popup_factura.py) para demostrar cómo un usuario podría ser engañado.
* El correo se envía directamente al servidor SMTP de la víctima (por ejemplo, un hMailServer en una máquina virtual Windows).

## 📋 Requisitos
* Python 3.6 o superior.
* El archivo PDF malicioso debe existir en el mismo directorio (por defecto factura_xe.pdf).
* La máquina víctima debe tener un servidor SMTP (como hMailServer) corriendo y accesible desde la máquina atacante.
* La IP de la víctima debe ser conocida y accesible en la red.

## 🛠️ Configuración
Antes de ejecutar el script, edita las siguientes variables en el código:

```python
IP_VICTIMA = "192.168.6.130"          # IP de la máquina con hMailServer
EMAIL_DESTINO = "juan.perez@blackwood.lab"   # Cuenta de correo de la víctima
EMAIL_SPOOF = "rrhh@empresa.lab"      # Remitente falso
ARCHIVO_MALICIOSO = "factura_xe.pdf"  # Nombre del PDF generado
```
Asegúrate de que el archivo PDF exista y que el servidor SMTP esté funcionando en la IP indicada (puerto 25).

# 🚀 Uso
Genera el PDF malicioso (por ejemplo, con el script popup_factura.py):

```bash
python popup_factura.py "Su nómina ha sido actualizada" factura_xe.pdf
Ejecuta el script de envío:
```

```bash
python send_test_email.py
Verifica la salida:
```
Si la conexión es exitosa, verás: >>> ATAQUE ENVIADO CON ÉXITO <<<.

Si hay errores, el script indicará posibles causas (firewall, servidor no disponible, etc.).

# 📧 Contenido del correo
El correo simula un aviso urgente de Recursos Humanos:

* **Asunto**: "AVISO IMPORTANTE: Nómina pendiente de firma"
* **Cuerpo**: Mensaje que insta a revisar el adjunto y firmarlo antes de una fecha límite.
* **Adjunto**: El PDF malicioso.

Este tipo de ingeniería social es común en ataques reales.

# 🔍 Análisis del código
El script utiliza la librería estándar smtplib y email.message para construir y enviar el mensaje.

**Pasos clave**:
1. Configuración de parámetros (IP, destinatario, remitente, archivo).
2. Creación del objeto EmailMessage:
    - Asunto, remitente, destinatario.
    - Cuerpo del mensaje en texto plano.

3. Adjuntar el archivo PDF:
    - Se lee en modo binario y se añade con add_attachment.

4. Conexión SMTP:
    - Se conecta al servidor en IP_VICTIMA:25 (sin autenticación, asumiendo un servidor abierto para pruebas).
    - Se envía el mensaje con send_message.

5. Manejo de errores: 
    - Archivo no encontrado.
    - Conexión rechazada (servidor no disponible o firewall).
    - Otros errores genéricos.

# 🧪 Entorno de pruebas recomendado
Atacante: Máquina Linux con Python (puede ser la misma donde se generó el PDF).

Víctima: Máquina virtual con Windows y hMailServer instalado y configurado.

Asegurar que el puerto 25 esté abierto en el firewall de Windows.

Crear una cuenta de correo (ej. juan.perez@blackwood.lab) en hMailServer.

Red: Ambas máquinas deben poder comunicarse (por ejemplo, en modo bridge o red interna).

# 📝 Notas adicionales
El script asume que el servidor SMTP no requiere autenticación. En entornos reales, es posible que necesites añadir credenciales.

El remitente es falsificado (EMAIL_SPOOF); muchos servidores modernos rechazarán correos spoofeados o los marcarán como spam. Para pruebas, deshabilita temporalmente las comprobaciones en hMailServer.

Si el PDF contiene JavaScript (como el de popup_factura.py), al abrirlo se mostrará el mensaje emergente, demostrando la ejecución automática de código.

# 🤝 Contribuciones
Si deseas mejorar el script (por ejemplo, añadir autenticación, soporte para TLS, o más opciones de personalización), siéntete libre de enviar un pull request o abrir un issue.

# 📄 Licencia
Este proyecto se distribuye bajo la licencia MIT. Puedes usarlo, modificarlo y compartirlo libremente, siempre que se mantenga el aviso de copyright y la limitación de responsabilidad.

¡Úsalo responsablemente y contribuye a la educación en ciberseguridad!

