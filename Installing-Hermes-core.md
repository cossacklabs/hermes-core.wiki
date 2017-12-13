To see Hermes-core working, you need to perform the following actions.

# **Install or build Hermes-core**

Hermes-core is available for the following versions of operating systems:       
`*.deb:`
- Debian: Wheezy, Jessie, Stretch;
- Ubuntu: Trusty Tahr, Xenial Xerus, Yakkety Yak, Zesty Zapus.

`*.rpm:`
- CentOS: 7.


## Installing for Debian / Ubuntu

**1. Import the public key used by Cossack Labs to sign packages:**
```console
wget -qO - https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```
> Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. You may need to install the apt-transport-https package before proceeding:**
```console
sudo apt-get install apt-transport-https
```

**3. Add Cossack Labs repository to your `sources.list`.**
You should add a line that specifies your OS name and the release name:
```console
deb https://pkgs.cossacklabs.com/stable/$OS $RELEASE main
```
* `$OS` should be `debian` or `ubuntu`.
* `$RELEASE` should be one of Debian or Ubuntu release names. You can determine this by running `lsb_release -cs`, if you have `lsb_release` installed.

We currently build packages for the following OS and RELEASE combinations:

- *Debian "Wheezy" (Debian 7)*
- *Debian "Jessie" (Debian 8)*
- *Debian "Stretch" (Debian 9)*
- *Ubuntu Trusty Tahr (Ubuntu 14.04)*
- *Ubuntu Xenial Xerus (Ubuntu 16.04)*
- *Ubuntu Yakkety Yak (Ubuntu 16.10)*
- *Ubuntu Zesty Zapus (Ubuntu 17.04)*

For example, if you are running *Debian 8 "Jessie"*, run:
```console
echo "deb https://pkgs.cossacklabs.com/stable/debian jessie main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```
>Note: If you want to install Hermes-core on a machine running Debian 9 "Stretch", the package management system will ask you to delete the newer version of libssl and replace it for the libssl version supported by [Themis](https://github.com/cossacklabs/themis) (libssl1.0-dev). Please check the list of the files to be removed to avoid breaking the dependencies on your machine. When unsure, please install Hemes-core following [these instructions](https://github.com/cossacklabs/hermes-core/wiki/Building-Hermes-core).

**4. Reload local package database:**
```console
sudo apt-get update
```
**5. Install the package**
```console
sudo apt-get install libhermes-core
```

If you want to run examples or tests, please install dev packages as well:

```console
sudo apt-get install libhermes-core libhermes-core-dev libthemis-dev
```


## Installing for CentOS / RHEL / OEL
> Note, we only build RPM packages for x86_64.

**1. Import the public key used by Cossack Labs to sign packages:**
```console
sudo rpm --import https://pkgs.cossacklabs.com/gpg
```
>Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. Create a Yum repository file for Cossack Labs package repository:**
```console
wget -qO - https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```
**3. Install the package:**
```console
sudo yum install libhermes-core
```

If you want to run examples or tests, please install dev packages as well:

```console
sudo yum install libhermes-core libhermes-core-devel libthemis-devel
```

## What to do next
Consider checking full tutorials to understand how to add and update blocks, grant READ and UPDATE access right for users and revoke access rights.

- [Usage examples](https://github.com/cossacklabs/hermes-core/wiki/Usage-examples) describe how examples work and what are possible usages for Hermes-core.
- [C tutorial](https://github.com/cossacklabs/hermes-core/wiki/C-tutorial), where both service and client app are written in C.
- [Python tutorial](https://github.com/cossacklabs/hermes-core/wiki/Python-tutorial), where service side is C-based, but client code runs on Python. 
- [Go tutorial](https://github.com/cossacklabs/hermes-core/wiki/Go-tutorial), where service side is C-based, but client code runs on Go. 
