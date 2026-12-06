# PICIR

<img src="./.github/social-preview.png" alt="PICIR: plataforma de ciberseguridad para redes internas. Un escudo al centro conectado a equipos con puertos abiertos, uno de ellos marcado en rojo." width="100%">

![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=fff)
![PySide6](https://img.shields.io/badge/PySide6-Qt-41CD52?logo=qt&logoColor=fff)
![Nmap](https://img.shields.io/badge/Nmap-requerido-0E83CD)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green)

**Plataforma Integral de Ciberseguridad para Infraestructura de Red.** Aplicación de escritorio para analizar redes internas: descubre equipos, escanea puertos y servicios con Nmap, detecta vulnerabilidades con su puntaje CVSS y guarda un historial de cada escaneo. También muestra los intentos de conexión registrados por un honeypot en un servidor remoto.

Es mi proyecto de título de Ingeniería Civil en Informática (Universidad de Los Lagos, 2025).

> **English:** PICIR is a desktop app (Python, PySide6) to analyze internal networks. It runs Nmap scans, flags vulnerabilities with their CVSS score, keeps a searchable history of every scan and shows connection attempts logged by a Dionaea honeypot. The interface is in Spanish.

> [!WARNING]
> Escanea solo redes y equipos propios o para los que tengas autorización. Escanear sin permiso puede ser ilegal.

## Qué hace

**Escaneo**
- Objetivo: una IP, un rango o un nombre de host. Si lo dejas vacío usa `scanme.nmap.org`, el servidor de pruebas de Nmap.
- Opciones: versión de servicios (`-sV`), sistema operativo (`-O`), vulnerabilidades (`--script vulners`), puertos UDP (`-sU`) y todos los puertos (`-p 1-65535`).
- Velocidad de T1 (sigiloso) a T5 (insano) y vista previa del comando de Nmap antes de ejecutarlo.
- Avisa y omite lo que no se puede hacer: sin privilegios de root no hay `-O` ni `-sU`, y sin internet no hay búsqueda de vulnerabilidades.

**Registros**
- Cada escaneo queda en una base SQLite local (`data/scans.db`) con sus equipos, puertos, servicios y vulnerabilidades.
- Filtros por fecha y por IP, y detalle de cada equipo con el CVSS de cada vulnerabilidad; las de CVSS 7.0 o más se marcan como explotables.

**Honeypot remoto**
- Se conecta por SSH (Paramiko) al servidor donde corre un honeypot [Dionaea](https://github.com/DinoTools/dionaea), permite elegir su base de datos navegando los archivos por SFTP y la descarga a una carpeta privada del usuario.
- Lista los intentos de conexión: fecha, IP de origen, puerto y protocolo, con filtro por fecha.

Además tiene tema claro y oscuro, y una ayuda por pestaña.

## Requisitos

- Python 3.12 o superior.
- [Nmap](https://nmap.org/download) instalado y en el `PATH`.
- Para `-O` y `-sU`, ejecutar con privilegios de administrador (root).
- En Linux, Qt necesita las bibliotecas de `xcb`. En Debian o Ubuntu:

  ```bash
  sudo apt-get install -y libxcb-cursor0 libxcb1 libxcb-glx0 libxcb-keysyms1 libxcb-image0 libxcb-shm0 libxcb-icccm4 libxcb-sync1 libxcb-xfixes0 libxcb-shape0 libxcb-randr0 libxcb-render-util0 libxcb-render0 libxcb-xinerama0 libxcb-xkb1
  ```

## Instalación y uso

Con [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/mr-dieggo/PICIR.git
cd PICIR
uv run src/main.py
```

Con `pip`:

```bash
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install pyside6 python-nmap paramiko
python src/main.py
```

Ejecútalo desde la raíz del repositorio: la base de escaneos se busca en `data/scans.db` y, si no existe, se crea vacía al iniciar a partir de `data/crear_scans.sql`. Para usar `-O` o `-sU` en Linux, inicia la aplicación con `sudo`.

## Estructura

```text
src/
├── main.py            # punto de entrada
├── core/              # escáner (Nmap), registros (SQLite) y conexión remota (SSH/SFTP)
├── ui/                # ventana principal y diálogos (PySide6)
├── styles/            # temas claro y oscuro
└── resources/icons/
data/                  # base de escaneos y esquemas SQL (escaneos y honeypot)
```

## Citar y licencia

Si usas PICIR en un trabajo académico, GitHub genera la cita desde [`CITATION.cff`](./CITATION.cff) (botón **Cite this repository**).

Publicado bajo licencia [MIT](./LICENSE). Hecho por [Diego Molina](https://mrdieggo.dev/).
