# Linux Installation (Ubuntu/Debian/Red Hat)

## Download

* [DEB for Ubuntu/Debian desktops (x86_64)](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb): the agent with a GUI and tray icon
* [Headless DEB for Ubuntu/Debian servers (any architecture)](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb): no GUI, only needs Node.js
* [RPM for Red Hat/CentOS/Fedora (x86_64)](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Docker image: `rvmey/triggercmdagent` on Docker Hub (amd64 and arm64). See [Docker](#docker).

These links always download the latest version. For Raspberry Pi, see the [Raspberry Pi Installation](./InstallRaspberryPi.md) guide.

## Install on an Ubuntu/Debian Desktop

Run these commands in a terminal as a **regular user** (not root):

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

If your system uses AppArmor, run this first:

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Then launch the agent:

```bash
triggercmdagent
```

A GUI window will appear. Log into [triggercmd.com](https://www.triggercmd.com), copy your token from the [Instructions page](https://www.triggercmd.com/user/computer/create), and paste it into the token prompt.

## Install on an Ubuntu/Debian Server (No GUI)

Use the headless package instead of the desktop one. It also installs your distribution's Node.js package, which the agent needs.

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

The agent needs Node.js 12 or newer. Check with `node --version`. Older releases such as Ubuntu 20.04 come with Node.js 10, so install a newer one from NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Then run the agent as a **regular user** (not root):

```bash
triggercmdagent
```

Log into [triggercmd.com](https://www.triggercmd.com), copy your token from the [Instructions page](https://www.triggercmd.com/user/computer/create), and paste it when prompted.

For locked-down servers, the [headless agent guide](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md) explains how to read the token from a file, start with no example commands, turn off parameters, and redact command output.

## Check the Download (Optional)

Each package has a SHA-256 checksum, signed with the TRIGGERcmd release key. To check a package you downloaded, run these commands in the same folder:

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

The key's fingerprint must be `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E`, which is also listed on [GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key). The last command must print `Good signature from "TRIGGERcmd Release Signing Key"`. gpg also warns that the key is not certified with a trusted signature: that's expected, because you checked the fingerprint yourself.

To pin a specific release of the headless agent, download `triggercmdagent-headless_<version>_all.deb` with its `.sha256` and `.sha256.asc` files instead. Those files are never replaced. See the [headless agent guide](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify).

## Install the Background Service

The background service keeps the agent running after you log out. It runs the agent as **root**, so commands run as root too. To run commands as a regular user, keep the agent running as that user instead, or use the [Docker image](#docker).

### Desktop

Right-click the TRIGGERcmd tray icon and select **Background Service → Install Background Service**.

### Server (Headless Package)

First stop the agent with **CTRL-C**, then run:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Service Management

Check if the service is running:

```bash
systemctl status triggercmdagent
```

Remove the background service on a desktop:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

Remove the background service on a server with the headless package:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Install on Red Hat/CentOS/Fedora

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

On a desktop, follow the token and background service steps for desktops above.

On a server without a GUI, install Node.js, then run the agent in console mode as a **regular user**:

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

Paste your token when prompted, stop the agent with **CTRL-C**, then install the background service:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

The `rvmey/triggercmdagent` image runs the headless agent in a container, on amd64 and arm64. Pass your token from the [Instructions page](https://www.triggercmd.com/user/computer/create), a name for the computer, and your commands:

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

Commands run inside the container. Keep the `tcmd-data` volume, so the container stays the same computer in your account when it's recreated.

For production, the [headless agent guide](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image) shows how to run it as a non-root user with a read-only filesystem, keep the token out of `docker inspect` with a mounted secret, and pin the image by version or digest.

## Verify

1. Log into [triggercmd.com](https://www.triggercmd.com).
2. Click **View Triggers**. You should see your computer listed with some built-in commands.
3. Click **Trigger** next to any command to test it.

## Video Walkthrough

[Linux Installation Walkthrough](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## Next Steps

* [Add your own commands](./Commands.md)
* [Trigger commands remotely](./TriggerCommands.md)
