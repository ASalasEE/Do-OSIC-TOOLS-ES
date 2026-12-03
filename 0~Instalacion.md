# Guía de Instalación y Despliegue de `IIC-OSIC-TOOLS` en Windows (WSL2)

> **Nota sobre el proyecto base:** Esta guía documenta un flujo de instalación alternativo y optimizado sobre Windows + WSL2 utilizando ventanas nativas (WSLg). Todo el entorno base, herramientas EDA y contenedores pertenecen al proyecto oficial [**iic-jku/iic-osic-tools**](https://github.com/iic-jku/iic-osic-tools) desarrollado por la Johannes Kepler University Linz (JKU).

---

## 1. Arquitectura del Entorno Configurado

La suite `iic-osic-tools` empaqueta herramientas de diseño de circuitos integrados de código abierto (`Xschem`, `ngspice`, `KLayout`, `Magic`, `Netgen`, `OpenLane`) junto con los PDK (`sky130A`, `gf180mcuD`, `ihp-sg13g2`) dentro de un contenedor Docker.

En esta arquitectura sobre Windows:
* **Motor de contenedores:** **Docker Desktop** en Windows gestiona el demonio de Linux (*Linux Engine*) y expone el socket `/var/run/docker.sock` hacia WSL2 mediante *WSL Integration*.
* **Entorno Linux:** Una instancia de **Ubuntu en WSL2** actúa como sistema anfitrión ligero para ejecutar los scripts Bash del repositorio.
* **Servidor gráfico nativo (WSLg):** Al iniciar con `./start_x.sh` en lugar de `./start_vnc.sh`, el contenedor redirige las ventanas X11/Wayland directamente al escritorio de Windows, permitiendo abrir cada herramienta en su propia ventana sin depender de un navegador web.

---

## 2. Instalación Paso a Paso

### Paso 1: Preparación de Docker Desktop y Ubuntu en WSL2

1. Instala **Docker Desktop** en Windows y verifica que la opción *Enable integration with my default WSL distro* esté activa en `Settings -> Resources -> WSL Integration`.
2. Desde **PowerShell**, instala Ubuntu en WSL2 y verifica su versión:
   ```powershell
   wsl --install -d Ubuntu
   wsl -l -v
   ```
3. Configura Ubuntu como distribución predeterminada (para evitar que `docker-desktop` tome el primer lugar al escribir `wsl`) y accede a tu directorio personal (`~`):
   ```powershell
   wsl --set-default Ubuntu
   wsl -d Ubuntu --cd ~
   ```

### Paso 2: Ejecución del Instalador Interactivo

Dentro de la terminal de Ubuntu, ejecuta el instalador oficial de prerrequisitos:

```bash
curl -fsSL https://osic.tools/install.sh | bash
```

> **Importante:** Durante el asistente interactivo, la decisión crítica es responder **No (`n`)** a la instalación de *Docker Engine* nativo dentro de Ubuntu para evitar conflictos con el motor ya provisto por Docker Desktop desde Windows.

#### Respuestas recomendadas en el asistente:

| Pregunta del Asistente | Respuesta | Justificación Técnica |
| :--- | :---: | :--- |
| *Accept full responsibility. Continue? [y/N]* | `y` | Autoriza el inicio del script interactivo. |
| *Install required components interactively? [y/N]* | `y` | Activa la confirmación paso a paso. |
| *Use Podman instead of Docker? [y/N]* | `N` | Usa **Docker** (opción por defecto), aprovechando Docker Desktop en lugar de Podman. |
| *Step: Update APT package lists [y/N]* | `y` | Actualiza los índices de repositorios de Ubuntu. |
| *Step: Install git and base utilities [y/N]* | `y` | Verifica utilidades base (`git`, `curl`, etc.). |
| *Step: Install Docker Engine (official repo) [y/N]* | `n` | **Omitido.** Docker Desktop ya provee el comando `docker` y el daemon hacia WSL2. |
| *Step: Clone IIC-OSIC-TOOLS repository [y/N]* | `y` | Clona el repositorio oficial en `~/iic-osic-tools`. |
| *Directory to clone into [~/iic-osic-tools]* | `Enter` | Acepta la ruta predeterminada y guarda la configuración en `~/.config/iic-osic-tools/env`. |

### Paso 3: Descarga de la Imagen y Arranque sin Navegador

Una vez clonado el repositorio, ingresa a la carpeta y lanza el script en modo X11/Wayland:

```bash
cd ~/iic-osic-tools
./start_x.sh
```

En este primer arranque, el script realizará automáticamente:
* Creación del directorio local de diseños en `~/eda/designs` (ej. `/home/<tu_usuario>/eda/designs`).
* Descarga de la imagen oficial `hpretl/iic-osic-tools:latest` ($\approx 4\text{ GB}$) desde Docker Hub.
* Creación e inicio del contenedor `iic-osic-tools_xserver_uid_1000`, entregando una terminal interna (`foss@...`) lista para abrir aplicaciones gráficas independientes (`xschem &`, `klayout &`, `magic &`).

---

## 3. Referencia: Flujos Oficiales de GitHub

La documentación oficial de [`iic-jku/iic-osic-tools`](https://github.com/iic-jku/iic-osic-tools) contempla también la clonación directa (si ya tienes dependencias instaladas) y distintos scripts según el servidor gráfico deseado:

```bash
# Clonación manual directa (alternativa al script install.sh)
git clone --depth=1 https://github.com/iic-jku/iic-osic-tools.git
cd iic-osic-tools

# En Linux nativo (Ubuntu/Debian/Arch), habilitar acceso X11 local:
xhost +local:docker

# Arrancar en modo ventana nativa o navegador:
./start_x.sh      # Ventanas gráficas independientes (X11/Wayland)
./start_vnc.sh    # Escritorio completo XFCE en http://localhost (clave: abc123)
```

### Comparativa de Scripts de Arranque

| Script | Sistema | Interfaz | Requisitos y Comportamiento |
| :--- | :--- | :--- | :--- |
| `./start_x.sh` | Linux / WSL2 | Ventana nativa | Usa WSLg (Windows 11) o X11 local (`xhost +local:docker` en Linux). Abre cada programa en su propia ventana sin navegador. |
| `./start_vnc.sh` | Linux / WSL2 | Navegador web | Levanta un servidor noVNC con escritorio XFCE completo en `http://localhost` (contraseña: `abc123`). |
| `.\start_x.bat` | Windows (CMD/PS) | Ventana nativa | Ejecuta desde PowerShell sin entrar a WSL; requiere un servidor X externo en Windows como **VcXsrv** (*Disable access control*). |
| `.\start_vnc.bat` | Windows (CMD/PS) | Navegador web | Arranca el contenedor directamente desde PowerShell y abre el entorno en el navegador. |
| `./start_shell.sh` | Linux / WSL2 | Solo terminal | Acceso CLI sin entorno gráfico (útil para simulaciones `ngspice` por lotes o flujos automatizados). |

---

## 4. Operación Diaria y Rutas Compartidas

* **Sincronización de archivos:** Todo archivo guardado dentro de `/foss/designs` en el contenedor se almacena de forma persistente en Ubuntu bajo `~/eda/designs`. Desde el Explorador de archivos de Windows puedes abrirlo escribiendo en la barra de direcciones:
  ```text
  \\wsl.localhost\Ubuntu\home\<tu_usuario>\eda\designs
  ```
* **Cambio de tecnología (PDK):** Dentro de la terminal del contenedor (`foss@...`), cambia el PDK activo antes de lanzar las herramientas mediante:
  ```bash
  sak-pdk gf180mcuD   # Cambia al proceso GlobalFoundries 180 nm
  sak-pdk sky130A     # Cambia al proceso SkyWater 130 nm
  xschem &            # Abre el editor de esquemáticos en ventana nativa
  ```
* **Sesiones futuras:** Con Docker Desktop abierto en Windows, basta con ejecutar en PowerShell `wsl` (o `wsl -d Ubuntu --cd ~`) y lanzar:
  ```bash
  cd ~/iic-osic-tools && ./start_x.sh
  ```
