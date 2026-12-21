# Accessing files on LUMI during service breaks

The **read-only** SFTP service at `sftp.lumi.csc.fi` can be used during most of the periods that the system is offline for security fixes. This service is also available during regular operations. It will be mostly available when the system is closed for applying security patches though this cannot be guaranteed as the security issue may even affect this minimal service. When the system is closed for updates, users should not count on the read-only sftp service running as not only does the service also need to be updated, but the Lustre filesystems are usually also updated in that period and hence not available. Even if the read-only sftp service is available during a system update, it may be closed without prior warning and transfers may not finish correctly.

It still remains essential that users transfer all important data to their home system as quickly as possible after the data is generated, not only because even read-only access to the data will not always be available during maintenance, but also because there is no data backup on LUMI.

You log in with your LUMI username, SSH key or SSH certificate, in the same way as you log in to the lumi login nodes.

The SFTP server supports **Read-only** access via the `sftp` and `scp` and `rclone` commands.

**Note:** `rsync` will not work with `sftp.lumi.csc.fi`. 

## Using sftp interactively

!!! tip
    The `sftp` command accepts the same configuration and command line arguments as the `ssh` command for specifying where to find the keys.

Open an SFTP session from your local computer with:

```bash
sftp <username>@sftp.lumi.csc.fi
```

You will get an `sftp>` prompt where you can browse the files on lumi and
download them to your local computer. The most commonly used commands are:

|Command             |Description|
|--------------------|-----------|
|`help`              |List all available commands (note that only 'read-only' options work for lumi)|
|`pwd`, `cd`, `ls`   |Show, change and list the remote directory on lumi|
|`lpwd`, `lcd`, `lls`|Show, change and list the local directory on your computer|
|`get <filename>`          |Download a file to the current local directory|
|`get -r <directory>`  |Download a directory and its contents|
|`get -a <filename>`       |Resume an interrupted download|
|`exit`              |Close the session|

For example, to download the file `results.tar.gz` from the scratch directory of
project `project_4001234` to the directory `~/data` on your local computer, run:

```text
$ sftp <username>@sftp.lumi.csc.fi
sftp> cd /scratch/project_4001234
sftp> ls
results.tar.gz  run1  run2
sftp> lcd ~/data
sftp> get results.tar.gz
sftp> exit
```

Commands that would change files on lumi, such as `put`, `rm`, `mkdir` and
`rename`, fail because the server is read-only.

## Using sftp in batch mode

To run `sftp` non-interactively, for example in a script, write the commands
into a file and pass it with the `-b` option. For example, to copy the directory `run1` and file `results.tar.gz` from lumi to the directory `data` on your local computer, create a file `download.txt` with the following content in your local directory:

```text
cd /scratch/project_4001234
lcd ~/data
get -r run1
get results.tar.gz
```

and run:

```bash
sftp -b download.txt <username>@sftp.lumi.csc.fi
```

You can also give the commands through standard input:

```bash
sftp -b - <username>@sftp.lumi.csc.fi <<EOF
get /scratch/project_4001234/results.tar.gz
EOF
```

In batch mode, `sftp` stops at the first command that fails. To continue even
if a command fails, prefix it with `-`, e.g.  
`- get missing_file.txt` .

Batch mode cannot ask for passphrases, so your SSH key must be added into your
SSH agent and your SSH certificate must be valid before you run the command.

## Using scp

You can also download files from `sftp.lumi.csc.fi` with `scp`. For example,
to copy the directory `/scratch/project_4001234/run1` to the current directory
on your local computer:

```bash
scp -r <username>@sftp.lumi.csc.fi:/scratch/project_4001234/run1 .
```

See [Copying files using scp](/firststeps/movingdata/index.html#copying-files-with-scp) for more on using `scp`. Note that only
downloads work with `sftp.lumi.csc.fi`.
