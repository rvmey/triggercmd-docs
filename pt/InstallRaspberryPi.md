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

## Iniciar o agente ao fazer login (opcional) :id=start-the-agent-when-you-log-in-optional

Em vez do serviço em segundo plano abaixo, você pode iniciar o agente com o seu próprio usuário sempre que fizer login. Assim os comandos são executados como você, não como root.

Pare o agente com **CTRL-C** e depois crie um serviço de usuário do systemd com o mesmo **usuário comum**:

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/triggercmdagent.service <<'EOF'
[Unit]
Description=TRIGGERcmd agent

[Service]
ExecStart=/usr/bin/triggercmdagent
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now triggercmdagent
```

Agora o agente inicia quando você faz login e para quando você sai da sessão. Para mantê-lo em execução depois de sair e iniciá-lo quando o Pi ligar, mesmo que ninguém faça login, execute:

```bash
sudo loginctl enable-linger $USER
```

Verifique-o com `systemctl --user status triggercmdagent` e veja o log com `journalctl --user -u triggercmdagent`. Para desativá-lo, execute `systemctl --user disable --now triggercmdagent`.

## Instalar o serviço em segundo plano

O serviço em segundo plano mantém o agente em execução depois que você sai da sessão. Ele executa o agente como **root**, então os comandos também são executados como root. Para executar os comandos com o seu próprio usuário, [inicie o agente ao fazer login](#start-the-agent-when-you-log-in-optional).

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
