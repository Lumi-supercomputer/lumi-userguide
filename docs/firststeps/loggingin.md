<!-- [terms-of-use]: https://www.lumi-supercomputer.eu/lumi-general-terms-of-use_1-0/
[support-account]: https://lumi-supercomputer.eu/user-support/need-help/account/
[myaccessid-profile]: https://mms.myaccessid.org/profile/
[mycsc-profile]: https://my.csc.fi/
[puttygen]: https://www.puttygen.com/#How_to_use_PuTTYgen
[support]: https://lumi-supercomputer.eu/user-support/need-help/
[registration]: ../accounts/registration.md
[connecting]: ../connecting/connecting_.md
[website-getstarted]: https://lumi-supercomputer.eu/get-started/
[jump-ssh-key]: #logging-in
[eidas-eduid]: https://puhuri.neic.no/user_guides/myaccessid_registration/ -->

[helpdesk]: ../helpdesk/index.md
[setup-ssh-key]: ../firststeps/SSH-keys.md


# Logging in (with an SSH client)


Connecting to LUMI via the command line is possible from all major OS. Once you
have completed the steps with [setting up SSH authentication][setup-ssh-key] and
everything has synchronized, you can connect using either your SSH certificate or SSH keys (depending on your access method).

!!! important
	If you are connecting with an SSH certificate (EuroHPC Federation Platform projects), please follow the access guideline in the **EFP documentation to [connect to a resource](https://docs.my-eurohpc.eu/aai/ssh/#connect-to-a-resource)**.


For other than EuroHPC Federation Platform projects, connect using SSH keys:

```bash
ssh -i <path-to-private-key> <username>@lumi.csc.fi
```

where you need to replace `<path-to-private-key>` with the path to the file
which contains your **private** key and `<username>` with your own
username.

You should have received your username via email when your account was created.
There may be a delay of up to a couple of hours from registering your SSH key
until your account is created on LUMI, please be patient. If you are still not
able to connect, please contact the [user support team][helpdesk].

You will be prompted for the passphrase of the SSH key which is the one you
entered when you generated the key. When you connect for the first time, you
will also be asked to check the host key fingerprint of the system and need to
type `yes` in order to accept it. The fingerprints of the LUMI login nodes are
listed in the table below. Please make sure that the host key fingerprint
matches one of these.

| Key type   | Fingerprint                                              |
|--------- --|----------------------------------------------------------|
| ED25519    | `SHA256:qCFZThjRw8nf0CiZ9rU7b6Zirjq8slAIl5r0xWaVoD0`     |
| RSA        | `SHA256:ypbqdMWtk9ZdXEROkeEpv+3PCEXWjPLGI79IXGHe9ac`     |
| ECDSA      | `SHA256:hY4mnRCYb8bRchTnVcFo7SqoHHHEsUh9Ym38F4sHN1Y`     |


!!! Info
    During maintenance breaks you may see a warning that the host key fingerprint has changed. This happens while the login node is rebooting and before the administrators put back the regular host keys or a warning that the system is still under maintenance. If you see this kind of warning, you will not be able to log in yet, even if you would accept the unknown key, which you should NOT do. _NEVER accept an unknown key fingerprint_. If there has been an announced maintenance, wait for the user communication that the login nodes are available again. However, this kind of warning can also occur momentarily when a single login node is being rebooted after issues with it (if it appears too quickly in the lumi.csc.fi host, or if you asked for this particluar login node). The warning will disappear once that login node is brought back available.

    Be aware that this kind of warning can also mean that someone may have hacked your computer or the network between you and LUMI, and redirect traffic to another server to try to steal information from you. Therefore you should NEVER accept an unknown host key.




## Troubleshooting

If you have trouble connecting to LUMI, you can run the SSH client with verbose
output enabled to get more information about what happens when you try to connect:

```bash
ssh -vvv -i <path-to-private-key> <username>@lumi.csc.fi
```

If you are unable to connect, and you contact the [user support team][helpdesk],
we recommend that you provide the output of this command as part of your
support request. Please include the output as text (copy from terminal, paste
into support request), not as pictures.

In case you have forgotten your username, it can be retrieved via the different
portals, depending on your resource allocator:

- the Puhuri Portal by clicking on the **Remote accounts** in the left menu
- myCSC by clicking on **My Profile** in the left menu
- the SUPR portal under **Account > Existing Accounts**


## LUMI login nodes (advanced)

LUMI has several login nodes, for reliability and for sharing the interactive workload. The name `lumi.csc.fi` points automatically to one of the login nodes - the IP address to which it resolves will belong to one of:

| Login node name     | IP Address          |
|--------- -----------|---------------------|
| `lumi-uan01.csc.fi` | 193.167.209.163     |
| `lumi-uan02.csc.fi` | 193.167.209.164     |
| `lumi-uan03.csc.fi` | 193.167.209.165     |
| `lumi-uan04.csc.fi` | 193.167.209.166     |

We recommend that you connect to `lumi.csc.fi` and not directly to a specific login node, but it is possible to do, and it may be necessary for certain advanced use cases.

The IP number block used for external connections from LUMI is `193.167.209.128/26`.
It contains the login nodes and also the NAT gateways for the compute nodes.
You may need to open up your firewall for access from these IP addresses,
if you want to connect to your own servers from inside LUMI.
