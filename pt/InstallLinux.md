# Instalação no Linux (Ubuntu/Debian/Red Hat)

## Download

* [DEB para desktops Ubuntu/Debian (x86_64)](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb): o agente com interface gráfica e ícone na bandeja
* [DEB sem interface gráfica para servidores Ubuntu/Debian (qualquer arquitetura)](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb): sem interface gráfica, só precisa do Node.js
* [RPM para Red Hat/CentOS/Fedora (x86_64)](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Imagem Docker: `rvmey/triggercmdagent` no Docker Hub (amd64 e arm64). Veja [Docker](#docker).

Esses links sempre baixam a versão mais recente. Para Raspberry Pi, veja o guia de [Instalação no Raspberry Pi](./pt/InstallRaspberryPi.md).

## Instalação em um desktop Ubuntu/Debian

Execute estes comandos em um terminal como **usuário comum** (não root):

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

Se o seu sistema usa AppArmor, execute isto primeiro:

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Depois inicie o agente:

```bash
triggercmdagent
```

Uma janela será aberta. Entre em [triggercmd.com](https://www.triggercmd.com), copie seu token da [página de instruções](https://www.triggercmd.com/user/computer/create) e cole-o no campo do token.

## Instalação em um servidor Ubuntu/Debian (sem interface gráfica)

Use o pacote sem interface gráfica em vez do pacote de desktop. Ele também instala o pacote Node.js da sua distribuição, de que o agente precisa.

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

O agente precisa do Node.js 12 ou mais recente. Verifique com `node --version`. Versões antigas como o Ubuntu 20.04 vêm com o Node.js 10; nesse caso, instale uma versão mais recente pelo NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Depois execute o agente como **usuário comum** (não root):

```bash
triggercmdagent
```

Entre em [triggercmd.com](https://www.triggercmd.com), copie seu token da [página de instruções](https://www.triggercmd.com/user/computer/create) e cole-o quando for solicitado.

Para servidores protegidos, o [guia do agente sem interface gráfica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md) (em inglês) explica como ler o token de um arquivo, começar sem comandos de exemplo, desativar parâmetros e ocultar dados na saída dos comandos.

## Verificar o download (opcional) :id=check-the-download-optional

Cada pacote tem uma soma de verificação SHA-256, assinada com a chave de publicação do TRIGGERcmd. Para verificar um pacote baixado, execute estes comandos na mesma pasta:

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

A impressão digital da chave deve ser `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E`, que também aparece no [GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key). O último comando deve mostrar `Good signature from "TRIGGERcmd Release Signing Key"`. O gpg também avisa que a chave não está certificada com uma assinatura confiável. Isso é esperado, porque você mesmo conferiu a impressão digital.

Para fixar uma versão específica do agente sem interface gráfica, baixe `triggercmdagent-headless_<version>_all.deb` com seus arquivos `.sha256` e `.sha256.asc`. Esses arquivos nunca são substituídos. Veja o [guia do agente sem interface gráfica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify) (em inglês).

## Instalar o serviço em segundo plano

O serviço em segundo plano mantém o agente em execução depois que você sai da sessão. Ele executa o agente como **root**, então os comandos também são executados como root. Para executar os comandos como um usuário comum, mantenha o agente em execução como esse usuário ou use a [imagem Docker](#docker).

### Desktop

Clique com o botão direito no ícone do TRIGGERcmd na bandeja e selecione **Background Serviço → Instalar Serviço Background**.

### Servidor (pacote sem interface gráfica)

Primeiro pare o agente com **CTRL-C** e depois execute:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Gerenciamento do serviço

Verifique se o serviço está em execução:

```bash
systemctl status triggercmdagent
```

Remova o serviço em segundo plano em um desktop:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

Remova o serviço em segundo plano em um servidor com o pacote sem interface gráfica:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Instalação no Red Hat/CentOS/Fedora

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

Em um desktop, siga os passos acima do token e do serviço em segundo plano para desktops.

Em um servidor sem interface gráfica, instale o Node.js e depois execute o agente no modo console como **usuário comum**:

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

Cole seu token quando for solicitado, pare o agente com **CTRL-C** e depois instale o serviço em segundo plano:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

A imagem `rvmey/triggercmdagent` executa o agente sem interface gráfica em um contêiner, em amd64 e arm64. Informe seu token da [página de instruções](https://www.triggercmd.com/user/computer/create), um nome para o computador e seus comandos:

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

Os comandos são executados dentro do contêiner. Mantenha o volume `tcmd-data` para que o contêiner continue sendo o mesmo computador na sua conta quando for recriado.

Para produção, o [guia do agente sem interface gráfica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image) (em inglês) mostra como executá-lo como um usuário sem privilégios de root com um sistema de arquivos somente leitura, manter o token fora do `docker inspect` com um segredo montado e fixar a imagem por versão ou digest.

## Testar

1. Entre em [triggercmd.com](https://www.triggercmd.com).
2. Clique em **Ver Triggers**. Seu computador deve aparecer com alguns comandos integrados.
3. Clique em **Trigger** ao lado de qualquer comando para testá-lo.

## Vídeo explicativo

[Instalação no Linux (vídeo)](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## Próximos passos

* [Adicione seus próprios comandos](./pt/Commands.md)
* [Execute comandos remotamente](./pt/TriggerCommands.md)
