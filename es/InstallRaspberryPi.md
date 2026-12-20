# Instalación en Raspberry Pi

## Descarga

* [DEB para Raspberry Pi](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

Este paquete funciona en todos los modelos de Raspberry Pi. Es un agente sin interfaz gráfica, y este enlace siempre descarga la versión más reciente.

## Instalación

Ejecute estos comandos en una terminal o por SSH:

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

Esto también instala el paquete de Node.js de Raspberry Pi OS, que el agente necesita.

El agente necesita Node.js 12 o posterior. Compruébelo con `node --version`. Raspberry Pi OS Buster y las versiones anteriores incluyen Node.js 10; en ese caso, instale una versión más reciente desde NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Para comprobar antes la descarga, consulte [Comprobar la descarga](./es/InstallLinux.md#check-the-download-optional) en la página de Linux.

## Configurar el token

Ejecute el agente como **usuario normal** (no root):

```bash
triggercmdagent
```

1. Inicie sesión en [triggercmd.com](https://www.triggercmd.com).
2. Copie su token de la [página de instrucciones](https://www.triggercmd.com/user/computer/create).
3. Péguelo en la terminal cuando se le solicite.

## Instalar el servicio en segundo plano

El servicio en segundo plano mantiene el agente en ejecución después de cerrar la sesión. Ejecuta el agente como **root**, así que los comandos también se ejecutan como root.

Detenga el agente con **CTRL-C** y luego instale el servicio:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Administración del servicio

Compruebe si el servicio está en ejecución:

```bash
systemctl status triggercmdagent
```

Quite el servicio en segundo plano:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

En un Raspberry Pi OS de 64 bits, también puede ejecutar el agente en un contenedor con la imagen `rvmey/triggercmdagent`. Consulte [Docker](./es/InstallLinux.md#docker) en la página de Linux.

## Comprobar

1. Inicie sesión en [triggercmd.com](https://www.triggercmd.com).
2. Haga clic en **View Triggers**. Debería ver su Raspberry Pi con algunos comandos integrados.
3. Haga clic en **Trigger** junto a cualquier comando para probarlo.

## Próximos pasos

* [Agregue sus propios comandos](./es/Commands.md)
* [Ejecute comandos de forma remota](./es/TriggerCommands.md)
