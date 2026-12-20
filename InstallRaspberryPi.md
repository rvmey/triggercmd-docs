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

## Install the Background Service

The background service keeps the agent running after you log out. It runs the agent as **root**, so commands run as root too.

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
