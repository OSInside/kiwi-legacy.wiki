# Motivation

[Vagrant](http://vagrantup.com) is a nice framework to implement consistent testing work environments based on virtualisation technologies. In order to run a system vagrant needs so called boxes. A box is a tarball containing a virtual disk image and some metadata.  If you need customized boxes you need to create them somehow. There is e.g. [veewee](https://github.com/jedi4ever/veewee) which builds boxes based on `autoyast`, and Vagrant itself provides [Packer](http://packer.io).  Both tools are based on the official distribution media (DVDs).  If such media does not exist for reasons like the distro is still under development or you want to use a collection of your own repositories, the kiwi way of building images might be helpful.  In addition you can use the kiwi image description as source for the [Open Build Service](http://openbuildservice.org/) which then allows building and maintaining boxes in the Build Service as a plus.

## Preparation

   kiwi provides an [example vagrant box template for openSUSE 13.1](https://github.com/openSUSE/kiwi/tree/master/doc/examples/extras/suse-13.1) and [SLES11 SP3](https://github.com/openSUSE/kiwi/tree/master/doc/examples/extras/suse-SLES11) as part of the `kiwi-doc` package

   ```
     $ zypper install kiwi-doc
   ```

   See also the [XML schema documentation](http://doc.opensuse.org/projects/kiwi/schema-doc/kiwi_xsd.html), in particular the sections on the [`<vagrantconfig>`](http://doc.opensuse.org/projects/kiwi/schema-doc/kiwi_xsd.html#vagrantconfig) and [`<machine>`](http://doc.opensuse.org/projects/kiwi/schema-doc/kiwi_xsd.html#machine) elements.

## Let us build the example template

   Once installed you can just build the vagrant box as follows

   ```
     $ cd /usr/share/doc/packages/kiwi/examples/extras

     $ kiwi --build suse-13.1/suse-vagrant-box -d /tmp/my-box
   ```

## Some words on the result

   As result below `/tmp/my-box` you will find among other files the `.box` and the `.json` files which are needed in order to add and run the box in vagrant. The `.box` file is a tarball containing the actual virtual disk image for the selected virtualisation provider which is in our case a `.qcow2` image for use with `libvirt` and some metadata which mostly duplicates the information from the `.json` file to have it packaged in one place too.

   The actual system inside of the virtual disk has to fulfill [some requirements which are documented on the vagrant pages](http://docs.vagrantup.com/v2/boxes/base.html).  The kiwi template description already cared for this requirements which were:

   * mandatory packages: `sudo`, `openssh` and `rsync`
   * users `root` and `vagrant` both configured to use `vagrant` as password
   * integration of `vagrant` `ssh` pubkey from here: https://github.com/mitchellh/vagrant/tree/master/keys
   * setup of `sshd` with `UseDNS` set to no
   * auto start of `sshd` at boot time
   * `sudo` configured to allow passwordless root permissions for `vagrant` user

   If you need further adaptions or you are interested in how exactly the image description looks like just go to [`/usr/share/doc/packages/kiwi/examples/extras/suse-13.1/suse-vagrant-box`](https://github.com/openSUSE/kiwi/tree/master/doc/examples/extras/suse-13.1/suse-vagrant-box) or [`/usr/share/doc/packages/kiwi/examples/extras/suse-SLES11/suse-vagrant-box`](https://github.com/openSUSE/kiwi/tree/master/doc/examples/extras/suse-SLES11/suse-vagrant-box) and take a look at the `config.xml` and the overlay root tree below the root/ directory

## Test the box

   This requires a correct vagrant installation on your machine including a running `libvirtd` and an up and running libvirt default network.

   In order to add the box this can be done in two ways. First the traditional way by just using the `.box` file and providing a name at the commandline:

   ```
     $ cd /tmp/my-box

     $ vagrant box add my-box VagrantBox-openSUSE-13.1.x86_64-1.13.1.box
   ```

  Or secondly if you want the box to have metadata similar to the boxes downloaded from https://vagrantcloud.com/ (e.g. a version number), then instead of the above call:

   ```
     $ cd /tmp/my-box

     $ vagrant box add VagrantBox-openSUSE-13.1.x86_64-1.13.1.json
   ```

With either method, you can now boot the box:

   ```
     $ cd /tmp/my-box

     $ vagrant init my-box

     $ vagrant up --provider libvirt

     $ vagrant ssh

     This is the Lime-JeOS 13.1 vagrant box.
     Have a lot of fun...
     vagrant@linux:~>
   ```

## References

   http://docs.vagrantup.com
