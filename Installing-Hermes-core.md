> Note: Depending on your permissions, adding sudo might be necessary! 

Hermes-core is available for installation from Cossack Labs' own repository for the following versions of operating systems:       
`*.deb:`
- Debian: Wheezy, Jessie, Stretch;
- Ubuntu: Precise Pangolin, Trusty Tahr, Xenial Xerus, Yakkety Yak, Zesty Zapus.

`*.rpm:`
- CentOS: 7.

If you would like to _build_ Hermes-core, see the [Building Hermes-core article in the documentation](https://github.com/cossacklabs/hermes-core/wiki/Building-Hermes-core).

## Installing for Debian

**1. Add the official GPG key for Cossack Labs:**
```console     
curl -fsSL https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```
**2. Verify fingerprint:**    
                   
Make sure that the key ID is `29CF C579 AD90 8838 3E37  A8FA CE53 BCCA C8FF FACB`
```console
$ sudo apt-key fingerprint | grep -A3 C8FFFACB`

pub   4096R/C8FFFACB 2017-07-14`
      Key fingerprint = 29CF C579 AD90 8838 3E37  A8FA CE53 BCCA C8FF FACB`
uid                  Cossack Labs Limited <dev@cossacklabs.com>`
```

**3. Add repository**     

_Variant 1_    
```console
sudo add-apt-repository \
  "deb https://pkgs.cossacklabs.com/stable/debian \
  $(lsb_release -cs) \
  main"
```

_Variant 2_    
```console
echo "deb https://pkgs.cossacklabs.com/stable/debian \
  $(lsb_release -cs) \
  main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```

**4. Update the apt package index:**     
```console
$ sudo apt-get update
```

**5. Install Hermes-core**
```console
$ sudo apt-get install hermes-core
```

## Installing for CentOS
 
**1. Add repository**        
_Variant 1_
```console
yum install -y yum-utils
sudo yum-config-manager \
    --add-repo \
    https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo
```

_Variant 2_
```console
curl -fsSL https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```

**2. Update the yum package index**
```console
sudo yum makecache fast
```

**3. Install packages**
```console
sudo yum install <hermes-core>
```

