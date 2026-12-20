# Raspberry Pi Installation

## Download

* [DEB for Raspberry Pi](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

This package works on all Raspberry Pi models. It is a headless (no GUI) agent, and this link always downloads the latest version.

## Install

Run these commands in a terminal or over SSH:

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

This also installs Raspberry Pi OS's Node.js package, which the agent needs.

The agent needs Node.js 12 or newer. Check with `node --version`. Raspberry Pi OS Buster and older come with Node.js 10, so install a newer one from NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

To check the download first, see [Check the Download](./InstallLinux.md#check-the-download-optional) on the Linux page.

## Set Up the Token

Run the agent as a **regular user** (not root):

```bash
triggercmdagent
```

1. Log into [triggercmd.com](https://www.triggercmd.com).
2. Copy your token from the [Instructions page](https://www.triggercmd.com/user/computer/create).
3. Paste it when prompted in the terminal.

## Start the Agent When You Log In (Optional)

Instead of the background service below, you can start the agent as your own user each time you log in. Commands then run as you, not as root.

Stop the agent with **CTRL-C**, then create a systemd user service as the same **regular user**:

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

The agent now starts when you log in, and stops when you log out. To keep it running after you log out, and start it when the Pi boots even if nobody logs in, run:

```bash
sudo loginctl enable-linger $USER
```

Check it with `systemctl --user status triggercmdagent`, and see its log with `journalctl --user -u triggercmdagent`. To turn it off, run `systemctl --user disable --now triggercmdagent`.

## Install the Background Service

The background service keeps the agent running after you log out. It runs the agent as **root**, so commands run as root too. To run commands as your own user, [start the agent when you log in](#start-the-agent-when-you-log-in-optional) instead.

Stop the agent with **CTRL-C**, then install the service:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Service Management

Check if the service is running:

```bash
systemctl status triggercmdagent
```

Remove the background service:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

On a 64-bit Raspberry Pi OS, you can run the agent in a container instead, with the `rvmey/triggercmdagent` image. See [Docker](./InstallLinux.md#docker) on the Linux page.

## Verify

1. Log into [triggercmd.com](https://www.triggercmd.com).
2. Click **View Triggers**. You should see your Raspberry Pi listed with some built-in commands.
3. Click **Trigger** next to any command to test it.

## Next Steps

* [Add your own commands](./Commands.md)
* [Trigger commands remotely](./TriggerCommands.md)
