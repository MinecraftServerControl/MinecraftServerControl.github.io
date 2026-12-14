---
layout: default
title: NeoForge
nav_order: 3
parent: Adjusting World & Server Properties
permalink: /docs/mscs/adjusting-world-server-properties/neoforge
---

# NeoForge
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## All Versions

[NeoForge][neoforge] has an easy to use installer that can be used to install all of the needed files to run a NeoForge server. [Download][download] the NeoForge installer `neoforge-neoforge-x.x.x.x-installer` and run the following as the `minecraft` user (`sudo su minecraft`) (Note: neoforge for Minecraft 26.1.2 is being used as an example.):

```bash
mkdir -p /opt/mscs/server/neoforge-26.1.2
cd /opt/mscs/server/neoforge-26.1.2
wget https://maven.neoforged.net/releases/net/neoforged/neoforge/26.1.2.130/neoforge-26.1.2.130-installer.jar
java -jar neoforge-26.1.2.130-installer.jar --installServer
```

> Please note that neoforge for Minecraft 26.1.2 will be used in the examples.

If you named the server directory `neoforge-26.1.2` in the first step with the `mkdir` command, the installer should install a bash script to `/opt/mscs/server/neoforge-26.1.2` and a bunch of library files in `/opt/mscs/server/neoforge-26.1.2/libraries/`.

There's an automatic and a manual way to apply the fixes needed for these versions. 

### Automatic

**In the `/opt/mscs/server/neoforge-26.1.2` directory**, execute these commands: 

```bash
sed -i "\|@[^\"]|s|@|@$(pwd)/|" run.sh
sed -i "s|\"\$@|--nogui &|g" run.sh
sed -i "s|libraries|$(pwd)/libraries|g" run.sh
sed -i "s|libraries|$(pwd)/libraries|g" libraries/net/neoforged/neoforge/*/unix_args.txt
```

<details>
<summary>Explanation of the sed commands</summary>

- `sed -i "\|@[^\"]|s|@|@$(pwd)/|" run.sh`: This matches all occurences of `@` that aren't followed by `"` and adds the current directory followed by a / to it (or rather, replaces the `@` with an `@` followed by the current directory).
- `sed -i "s|\"\$@|--nogui &|g" run.sh`: This adds `--nogui ` in front of `"$@`, with `&` being the matched pattern.
- `sed -i "s|libraries|$(pwd)/libraries|g" run.sh`: This replaces `@libraries/net/neoforged/neoforge/26.1.2.130/unix_args.txt` with its full directory path in the `bash.sh` file.
- `sed -i "s|libraries|$(pwd)/libraries|g" libraries/net/neoforged/neoforge/*/unix_args.txt`: This adds the current path to all occurences of the word libraries in the `unix_args.txt` file. Because the directory contains the neoforge version (for example `26.1.2.130`), `*` is used as a wildcard.

----

</details>

Continue below at [Create a Server (26.1.2)](#create-a-server-2612)

### Manual

In the `/opt/mscs/server/neoforge-26.1.2` directory, edit `run.sh`. 

(GNU nano is an easy to use command-line text editor if you plan to edit the file from the terminal. Install it with `sudo apt install nano` if you are using a Debian based distro. In the following instructions, to edit a file with GNU nano, replace `editor` with `nano`.)

```bash
cd /opt/mscs/server/neoforge-26.1.2
editor run.sh
```

The original `run.sh` script wil include `java @user_jvm_args.txt @libraries/net/neoforged/neoforge/26.1.2.130/unix_args.txt "$@"`

The `@user_jvm_args.txt` and the `@libraries/net/neoforged/neoforge/26.1.2.130/unix_args.txt` need to be replaced with their full directory path. You should also include `--nogui` at the end **of the same line** before the `"$@"`. The file should now look like this:

```bash
#!/usr/bin/env sh
# NeoForge requires a configured set of both JVM and program arguments.
# Add custom JVM arguments to the user_jvm_args.txt
# Add custom program arguments {such as nogui} to this file in the next line before the "$@" or
#  pass them to this script directly
java @/opt/mscs/server/neoforge-26.1.2/user_jvm_args.txt @/opt/mscs/server/neoforge-26.1.2/libraries/net/neoforged/neoforge/26.1.2.130/unix_args.txt --nogui "$@"
```

Now the `unix_args.txt` file mentioned in `run.sh` needs to be edited as well to include the full directory paths. Change the directory to the one containing the `unix_args.txt` file, create a backup in case you mess up the editing, and then edit the original.

```bash
cd /opt/mscs/server/neoforge-26.1.2/libraries/net/neoforged/neoforge/26.1.2.130/
cp unix_args.txt unix_args_backup.txt
editor unix_args.txt
```

Every path that includes `libraries/[...]` has to be replaced with their full directory path: `/opt/mscs/server/neoforge-26.1.2/libraries/[...]`. If your editor of choice is GNU nano, this can be done by pressing `<Ctrl-\>`, typing `libraries` and pressing enter, then typing the full path name. In this case it would be `/opt/mscs/server/neoforge-26.1.2/libraries`, then press enter, then press `<a>` to replace all. 

If you mess this up, you can always delete the `unix_args.txt` file and make another one using the backup, and start editing again.

```bash
rm unix_args.txt
cp unix_args_backup.txt unix_args.txt
editor unix_args.txt
```

### Create a Server (26.1.2)

```bash
mscs create neoforge 25565
```

`neoforge` can be replaced with any name. Ensure that port `25565` is an unused port, or change it if nessessary.

This will create the directory `neoforge` in `/opt/mscs/worlds` as well as the `server.properties` and `mscs.properties`
files:

Change the directory to the world that was created and modify the `mscs.properties` file.

```bash
cd /opt/mscs/worlds/neoforge
editor mscs.properties
```

Add/alter these lines, replacing versions and file paths as needed:

```ini
mscs-client-version=26.1.2
mscs-server-version=26.1.2
mscs-server-command=/opt/mscs/server/neoforge-26.1.2/run.sh
mscs-server-url=
```

You may also want to increase the initial RAM and possibly even the maximum RAM. To do this, edit the `user_jvm_args.txt` file.

```bash
cd /opt/mscs/server/neoforge-26.1.2/
editor user_jvm_args.txt
```

Now add all the java arguments you wish. For example, to allocate a minimum of 4GB and a maximum of 6GB, you would make the `user_jvm_args.txt` file look something like this:

```ini
# Xmx and Xms set the maximum and minimum RAM usage, respectively.
# They can take any number, followed by an M or a G.
# M means Megabyte, G means Gigabyte.
# For example, to set the maximum to 3GB: -Xmx3G
# To set the minimum to 2.5GB: -Xms2500M

# A good default for a modded server is 4GB.
# Uncomment the next line to set it.
-Xms4G -Xmx6G
```

## Server Control

If the server fails to start, the `eula.txt` file may need to be edited and accepted:

```bash
editor /opt/mscs/worlds/neoforge/eula.txt
```

Change `false` to `true`

```ini
eula=true
```

Stop then Start the server:

```bash
mscs stop neoforge
mscs start neoforge
```

The server should start up and run.

The server startup can be monitored by running:

```bash
mscs watch neoforge
```

Once you are done watching the server boot up, you can press `<Ctrl-C>` to detach.

Simply add mods as you would normally by dragging them into the `/opt/mscs/worlds/neoforge/mods` folder, assuming `neoforge`
is the name of your world.

[neoforge]: https://neoforged.net/
[download]: https://maven.neoforged.net/releases/net/neoforged/neoforge/
[neoforge-26.1.2_release_notes]: https://maven.neoforged.net/releases/net/neoforged/neoforge/26.1.2.130/neoforge-26.1.2.130-changelog.txt
