# Instalação no Raspberry Pi

## Download

* [DEB para Raspberry Pi](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

Este pacote funciona em todos os modelos de Raspberry Pi. É um agente sem interface gráfica, e este link sempre baixa a versão mais recente.

## Instalação

Execute estes comandos em um terminal ou por SSH:

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

Isso também instala o pacote Node.js do Raspberry Pi OS, de que o agente precisa.

O agente precisa do Node.js 12 ou mais recente. Verifique com `node --version`. O Raspberry Pi OS Buster e versões anteriores vêm com o Node.js 10; nesse caso, instale uma versão mais recente pelo NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Para verificar o download antes, veja [Verificar o download](./pt/InstallLinux.md#check-the-download-optional) na página do Linux.

## Configurar o token

Execute o agente como **usuário comum** (não root):

```bash
triggercmdagent
```

1. Entre em [triggercmd.com](https://www.triggercmd.com).
2. Copie seu token da [página de instruções](https://www.triggercmd.com/user/computer/create).
3. Cole-o no terminal quando for solicitado.

## Instalar o serviço em segundo plano

O serviço em segundo plano mantém o agente em execução depois que você sai da sessão. Ele executa o agente como **root**, então os comandos também são executados como root.

Pare o agente com **CTRL-C** e depois instale o serviço:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Gerenciamento do serviço

Verifique se o serviço está em execução:

```bash
systemctl status triggercmdagent
```

Remova o serviço em segundo plano:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

Em um Raspberry Pi OS de 64 bits, você também pode executar o agente em um contêiner com a imagem `rvmey/triggercmdagent`. Veja [Docker](./pt/InstallLinux.md#docker) na página do Linux.

## Testar

1. Entre em [triggercmd.com](https://www.triggercmd.com).
2. Clique em **Ver Triggers**. Seu Raspberry Pi deve aparecer com alguns comandos integrados.
3. Clique em **Trigger** ao lado de qualquer comando para testá-lo.

## Próximos passos

* [Adicione seus próprios comandos](./pt/Commands.md)
* [Execute comandos remotamente](./pt/TriggerCommands.md)
