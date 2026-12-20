# Instalación en Linux (Ubuntu/Debian/Red Hat)

## Descarga

* [DEB para escritorios Ubuntu/Debian (x86_64)](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb): el agente con interfaz gráfica e icono en la bandeja
* [DEB sin interfaz gráfica para servidores Ubuntu/Debian (cualquier arquitectura)](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb): sin interfaz gráfica, solo necesita Node.js
* [RPM para Red Hat/CentOS/Fedora (x86_64)](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Imagen de Docker: `rvmey/triggercmdagent` en Docker Hub (amd64 y arm64). Consulte [Docker](#docker).

Estos enlaces siempre descargan la versión más reciente. Para Raspberry Pi, consulte la guía de [Instalación en Raspberry Pi](./es/InstallRaspberryPi.md).

## Instalación en un escritorio Ubuntu/Debian

Ejecute estos comandos en una terminal como **usuario normal** (no root):

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

Si su sistema usa AppArmor, ejecute esto primero:

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Luego inicie el agente:

```bash
triggercmdagent
```

Aparecerá una ventana. Inicie sesión en [triggercmd.com](https://www.triggercmd.com), copie su token de la [página de instrucciones](https://www.triggercmd.com/user/computer/create) y péguelo en la solicitud del token.

## Instalación en un servidor Ubuntu/Debian (sin interfaz gráfica)

Use el paquete sin interfaz gráfica en lugar del de escritorio. También instala el paquete de Node.js de su distribución, que el agente necesita.

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

El agente necesita Node.js 12 o posterior. Compruébelo con `node --version`. Las versiones antiguas como Ubuntu 20.04 incluyen Node.js 10; en ese caso, instale una versión más reciente desde NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Luego ejecute el agente como **usuario normal** (no root):

```bash
triggercmdagent
```

Inicie sesión en [triggercmd.com](https://www.triggercmd.com), copie su token de la [página de instrucciones](https://www.triggercmd.com/user/computer/create) y péguelo cuando se le solicite.

Para servidores protegidos, la [guía del agente sin interfaz gráfica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md) (en inglés) explica cómo leer el token desde un archivo, empezar sin comandos de ejemplo, desactivar los parámetros y ocultar datos en la salida de los comandos.

## Comprobar la descarga (opcional) :id=check-the-download-optional

Cada paquete tiene una suma de comprobación SHA-256, firmada con la clave de publicación de TRIGGERcmd. Para comprobar un paquete descargado, ejecute estos comandos en la misma carpeta:

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

La huella digital de la clave debe ser `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E`, que también aparece en [GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key). El último comando debe mostrar `Good signature from "TRIGGERcmd Release Signing Key"`. gpg también advierte que la clave no está certificada con una firma de confianza. Es lo esperado, porque usted mismo comprobó la huella digital.

Para fijar una versión concreta del agente sin interfaz gráfica, descargue en su lugar `triggercmdagent-headless_<version>_all.deb` con sus archivos `.sha256` y `.sha256.asc`. Esos archivos nunca se reemplazan. Consulte la [guía del agente sin interfaz gráfica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify) (en inglés).

## Instalar el servicio en segundo plano

El servicio en segundo plano mantiene el agente en ejecución después de cerrar la sesión. Ejecuta el agente como **root**, así que los comandos también se ejecutan como root. Para que los comandos se ejecuten como un usuario normal, mantenga el agente en ejecución como ese usuario o use la [imagen de Docker](#docker).

### Escritorio

Haga clic derecho en el icono de TRIGGERcmd en la bandeja y seleccione **Servicio de fondo → Instalar servicio en segundo plano**.

### Servidor (paquete sin interfaz gráfica)

Primero detenga el agente con **CTRL-C** y luego ejecute:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Administración del servicio

Compruebe si el servicio está en ejecución:

```bash
systemctl status triggercmdagent
```

Quite el servicio en segundo plano en un escritorio:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

Quite el servicio en segundo plano en un servidor con el paquete sin interfaz gráfica:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Instalación en Red Hat/CentOS/Fedora

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

En un escritorio, siga los pasos anteriores del token y del servicio en segundo plano para escritorios.

En un servidor sin interfaz gráfica, instale Node.js y luego ejecute el agente en modo consola como **usuario normal**:

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

Pegue su token cuando se le solicite, detenga el agente con **CTRL-C** y luego instale el servicio en segundo plano:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

La imagen `rvmey/triggercmdagent` ejecuta el agente sin interfaz gráfica en un contenedor, en amd64 y arm64. Indique su token de la [página de instrucciones](https://www.triggercmd.com/user/computer/create), un nombre para la computadora y sus comandos:

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

Los comandos se ejecutan dentro del contenedor. Conserve el volumen `tcmd-data` para que el contenedor siga siendo la misma computadora en su cuenta cuando se vuelva a crear.

Para producción, la [guía del agente sin interfaz gráfica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image) (en inglés) muestra cómo ejecutarlo como un usuario sin privilegios de root con un sistema de archivos de solo lectura, mantener el token fuera de `docker inspect` con un secreto montado y fijar la imagen por versión o por digest.

## Comprobar

1. Inicie sesión en [triggercmd.com](https://www.triggercmd.com).
2. Haga clic en **View Triggers**. Debería ver su computadora con algunos comandos integrados.
3. Haga clic en **Trigger** junto a cualquier comando para probarlo.

## Video explicativo

[Instalación en Linux (video)](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## Próximos pasos

* [Agregue sus propios comandos](./es/Commands.md)
* [Ejecute comandos de forma remota](./es/TriggerCommands.md)
