# Configuración de seguridad y personalización del sistema para cumplir con el Esquema Nacional de Seguridad (ENS)

Este paquete automatiza la configuración de seguridad básica y la personalización del entorno gráfico en sistemas Linux con entorno gráfico para cumplir con la norma del Esquema Nacional de Seguridad (ENS).

Está diseñado para ser instalado en entornos corporativos donde se desee aplicar una configuración estandarizada de seguridad y presentación.

## ✅ Funcionalidades

Al instalar este paquete, se aplicarán las siguientes configuraciones:

- 🦠 **Antivirus ClamAV**.
  Se instala y configura correctamente el antivirus [ClamAV](https://www.clamav.net/) para protección básica frente a malware.

- 📢 **Aviso informativo en el login (popup)**.
  Se muestra un mensaje de advertencia o información al usuario cuando inicia sesión, mediante una ventana emergente (popup), avisando del uso correcto del sistema.

- 👥 **Bloqueo de usuarios tras múltiples intentos fallidos**.
  Se configura el sistema para bloquear a un usuario durante **15 minutos** tras **5 intentos fallidos** de login (mediante el módulo de seguridad `faillock`).

- 🖼️ **Wallpaper corporativo**.
  Se instala una imagen corporativa en `/usr/share/backgrounds/`, que se establece como fondo de escritorio.

- 🖼️ **Configuración del fondo en pantalla de login (LightDM)**.
  Se configura **LightDM** para mostrar automáticamente el fondo corporativo durante el login.

- 👥 **Ocultación de la lista de usuarios en pantalla de login**.
  Se configuran los siguientes gestores de sesión para ocultar la lista de usuarios y reforzar la privacidad:
  - `lightdm`
  - `sddm`
  - `gdm3`

- 🛠 **Actualización automática y segura del sistema**.
  Configura APT para actualizar listas de paquetes, descargar e instalar actualizaciones críticas automáticamente cada día, limpiar cachés semanalmente y reiniciar el sistema de forma controlada a las 02:00 si es necesario.

- 🚫 **Desactiva la posibilidad de utilizar dispositivos de almacenamiento USB**.
  Se configura udev apropiadamente para impedir el reconocimiento de dispositivos de almacenamiento USB, eliminando el riesgo de exposición a agentes externos.

- 💾 **Añade un script que permite el borrado seguro de cualquier dispositivo de almacenamiento**.
  Se añade un script bash que permite el borrado seguro de cualquier dispositivo de almacenamiento.
  Gracias a Teo Ruiz por su aportación original: https://gist.github.com/teoruiz/c6a200e4c3c891885acb53e4fb5faa70

- 🚫 **Blacklists configurables para los navegadores Google Chrome y Mozilla Firefox**.
  Se han generado un par de ficheros de ejemplo con urls prohibidas para los navegadores citados.

- 🍪 **Añade un script que permite la limpieza de cookies de los navegadores del usuario**.
  Se añade un script bash que permite la limpieza de cookies de los navegadores utilizados por el usuario (soporta Firefox, Chrome, Chromium y Brave).

- 🌍 **Navegación segura sobre DNS**.
  Configura el sistema y los navegadores principales (Firefox y Chrome) para utilizar DNS over TLS y DNSSEC. Añade los servidores DNS de Cloudflare por defecto al sistema para garantizar esta configuración.

- 🛠 **Personalización de configuraciones para los navegadores Google Chrome y Mozilla Firefox**.
  Se han añadido ajustes adicionales a los ficheros de configuración de los navegadores para evitar brechas de seguridad.

## 🛠️ Generación del paquete debian

### 🔧 Requisitos para generar el paquete Debian

- Sistema operativo Debian/Ubuntu
- Herramientas de desarrollo de Debian:

```bash
sudo apt-get update
sudo apt-get install build-essential dh-python devscripts debhelper
```

### 📦 Pasos para generar el paquete Debian

1. Clone el repositorio:
`git clone https://github.com/cronotrunks/ens-compliance.git`

2. Navegue al directorio del proyecto:
`cd ens-compliance`

3. Modifica el fichero src/bg-crononauta-1920x1080-dark.png con el fondo corporativo de tu empresa

4. Modifica la home page de Google Chrome y Mozilla Firefox en los ficheros `src/blocklist.json` y `src/policies.json` respectivamente

5. Genere el paquete Debian (este comando generará el paquete .deb en el directorio padre):
`dpkg-buildpackage -us -uc -b`

6. Instale el paquete generado:
`sudo dpkg -i ../ens-compliance_*.deb`

7. Resuelva posibles dependencias faltantes:
`sudo apt-get install -f`

## 📥 Instalación

Para instalar este paquete, puedes usar tu gestor de paquetes habitual (por ejemplo `dpkg -i` o `apt` si se proporciona en un repositorio).

Durante la instalación, aparecerá un **diálogo de configuración de PAM**.
En ese momento, selecciona las opciones relacionadas con `faillock` para que el sistema aplique correctamente las políticas de bloqueo tras intentos fallidos.

## Configuración del MFA

Este paquete instala *libpam-google-authenticator*, que provee el programa *google-authenticator* y el módulo *pam_google_authenticator.so*.

### Pasos para activar la autenticación en dos pasos (MFA)

Cada usuario debe:

1. **Generar un archivo de clave secreta** en su carpeta personal ejecutando con el comando:

   `google-authenticator`

   Se recomienda instalar `qrencode` para generar un QR escaneable en la propia terminal y facilitar la configuración en la app autenticadora.

   Durante el proceso, el sistema mostrará:
   - Un código QR (puedes escanearlo con tu app de autenticación).
   - Una clave secreta (puedes introducirla manualmente en la app).
   - Códigos de emergencia (guárdalos en un lugar seguro, son tu única forma de acceso si pierdes el móvil).

   Además, el proceso te hará varias preguntas. Se recomienda responder de la siguiente forma:

    - y → usar tokens basados en tiempo (TOTP).

    - y → actualizar el archivo ~/.google_authenticator.

    - y → deshabilitar múltiples usos del mismo código.

    - n → mantener ventana de 30s (ajústalo solo si tienes problemas de sincronización de hora).

    - y → habilitar rate-limiting.

2. **Configurar la app autenticadora** en tu móvil:
   - Instala una app como Google Authenticator FreeOTP, Aegis o Bitwarden .
   - Escanea el QR o introduce la clave secreta manualmente.
   - La app generará un código nuevo cada 30 segundos.


## 🔧 Requisitos

- Distribuciones Linux basadas en Debian/Ubuntu
- Gestores de sesión soportados: `lightdm`, `sddm`, `gdm3`

## 📬 Contribuciones
Las contribuciones son bienvenidas. Por favor, siga estos pasos:

- Haga un fork del repositorio
- Cree una rama para su funcionalidad (git switch -c feature/new-feature)
- Realice sus cambios y haga commit (git commit -m 'Add new feature')
- Haga push a la rama (git push origin feature/new-feature)
- Abra un Pull Request

## 📄 Licencia

Este paquete se distribuye bajo la licencia GPL v2. Consulta el archivo `LICENSE` para más detalles.
