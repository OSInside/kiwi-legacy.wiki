The following requires kiwi >= v5.06.88

vagrant is a nice framework to implement consistent testing work environments based on virtualisation technologies. In order to run a system vagrant needs so called boxes. A box is a tarball containing a virtual disk image and some metadata. If you need customized boxes you need to create them somehow. There is e.g veewee which builds boxes based on autoyast and vagrant itself provides packer (http://packer.io). Both tools are based on the official distribution media (DVD's). If such media does not exist for reasons like the distro is still under development or you want to use a collection of your own repositories the kiwi way of building images might be helpful.

## Preparation

With kiwi there is an alternative way to create a box. One advantage is that you can use the image description inside of the opensuse buildservice which allows maintenance and distributing of boxes. For the description you can start with one of the JeOS image templates provided by the kiwi-templates package and clone it.

```
kiwi --clone suse-13.1-JeOS -d /tmp/my-vagrant-base-box
```

Now do the following adaptions needed for vagrant

### Mandatory packages
```
<package name="sudo"/>
<package name="openssh"/>
```

### Image type and format
The image type must be a virtual disk formatted as a vagrant box. The required metadata is needed by vagrant in order to run the machine with the correct virtualization instance and its parameters

```
<type image="vmx" ... format="vagrant">
  <vagrantconfig provider="libvirt" virtualsize="16"/>
</type>
```

### Users
vagrant requires the user root with password set to vagrant and a user vagrant which is normally used for ssh operations on this host. You can create a password hash with kiwi or any other tool you trust more :)

```
kiwi --createpassword
```

```
<users group='root'>
  <user name='root' password='pwd-hash' home='/root'/>
</users>

<users group='vagrant'>
  <user name='vagrant' home='/home/vagrant'/>
</users>
```

### SSH key pairs and setup
To configure SSH access with the insecure keypair, place the public key into the ~/.ssh/authorized_keys file for the "vagrant" user as overlay file in your kiwi image description. You can get the keys from here: https://github.com/mitchellh/vagrant/tree/master/keys. 

place a default etc/ssh/sshd_config as overlay file containing
```
UseDNS no
```

make sure your config.sh starts the sshd servce

```
suseInsertService sshd
```

### sudo setup
ensure that `/etc/sudoers` contains the following line:

```
vagrant ALL=(ALL) NOPASSWD: ALL
```

This can either be done with an overlay file or a simple `echo "..." >>/etc/sudoers` which gets run in the `chroot` at image build-time.

## Build the box
In order to build call kiwi as follows
```
kiwi --build /tmp/my-vagrant-base-box \
     -d /tmp/my-vagrant-box-result --type vmx
```

## Test the box
This requires a correct vagrant installation on your machine.
```
cd /tmp/my-vagrant-box-result
vagrant box add my-box my-box.box
```

If you want the box to have metadata similar to the boxes downloaded from https://vagrantcloud.com/ (e.g. a version number), then instead of the above you can create `my-box.json` in the same directory as the `.box` file, containing something like:

```
{
  "name": "my-vagrant-cloud-id/my-box",
  "description": "This box contains some cool stuff.",
  "versions": [{
    "version": "0.0.1",
    "providers": [{
      "name": "virtualbox",
      "url": "my-box.box"
    }]
  }]
}
```

and then instead of adding the box directly, add the JSON file:

```
cd /tmp/my-vagrant-box-result
vagrant box add my-box.json
```

With either method, you can now boot the box:

```
vagrant init my-box
vagrant up
```

## References
http://docs.vagrantup.com/v2/boxes/base.html
