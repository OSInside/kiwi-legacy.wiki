Motivation
==========

when building images issues like the following short list could appear

* Build should not happen as root user
* Build environment is not suitable for the image to become build
* There is no control structure which allows to ask if a new build is required
* Changes to the host the image is build on are not acceptable

If any of these apply to your project it's better to target the build
to a container. A container is an encapsulated environment which only
shares the linux kernel and the device nodes with the host. If even this
is too much connection to the host system a build should happen in a
dedicated virtual or physical machine.

This short article describes how you can perform the build process in
a docker container using the dice containment build system which is
available for the kiwi image builder

Preparation
===========

In order to build contained the following components are needed:

1. vagrant - a framework to run provision and control virtual machine
   and container instances
2. dice - a containment build system for kiwi
3. docker - a container manager based on LXC
4. docker ready kiwi build containers


Installing vagrant
==================

Installing vagrant is documented well here:
https://docs.vagrantup.com/v2/installation/index.html
At the time writing this article I have used the vagrant
package: vagrant-1.6.5-1.x86_64. This step requires root permissions

Installing and setup dice
=========================

dice is available as packages in the buildservice project here
http://download.opensuse.org/repositories/Virtualization:/Appliances
In addition I recommend to install some kiwi templates to have an
image description template to build an image from.
The following requires root permissions

```
$ zypper in [appropriate-distro-from-Virtualization-Appliances]
$ zypper in dice kiwi-templates
```

Once installed we need the default ssh key to allow access to the
later container. Please note this is not a secure key because the
private key is not protected. For local running containers this is
normally not an issue. The following should be done as the user
who is intended to build images and should not be the root user

```
mkdir -p ~/.dice/key
cp -a /usr/share/doc/packages/dice/key/vagrant ~/.dice/key
```

Installing and setup docker
===========================

on openSUSE >= 13.1 and SLES12 docker is part of the distribution and
can be easily installed with zypper. The following requires root
permissions

```
$ zypper in docker
```

I don't recommend to use any older openSUSE or SLES distribution, or in
other words I did not have tested the mentioned components on older
distributions. Please make sure you put the user who is intended to
build images into the docker group

```
$ vi /etc/group

docker:x:496:builduser
```

You have to logout and login again to make such a change effective

Once this is done you need to setup the docker storage backend.
By default docker uses the device mapper to manage the storage for
the containers it starts. Unfortunately this does not work if the
container builds images because then you run into conflicts with
tools like kpartx which itself maps devices using the device mapper.
Fortunately there is a solution for docker which allows us to use
btrfs as the storage backend. In order to setup this perform the
following as root user:

```
$ qemu-img create /var/lib/docker-storage.btrfs 20g
$ mkfs.btrfs /var/lib/docker-storage.btrfs
$ mkdir -p /var/lib/docker
$ mount /var/lib/docker-storage.btrfs /var/lib/docker

$ vi /etc/fstab
/var/lib/docker-storage.btrfs /var/lib/docker btrfs defaults 0 0
```

Finally start the docker daemon

```
systemctl restart docker
```

Downloading kiwi build box and import to docker
===============================================

All of the following should be done as the user who is intended to
build images.

In order to build contained the docker container system
has to start a privileged system container. Such a container must be
imported before docker can do this. For the purpose of calling kiwi inside
of such a container I have built them as a service for customers here:
[KIWI-Build-Boxes](http://download.opensuse.org/repositories/Virtualization:/Appliances:/Images/images)

Download the .tar.bz2 file which starts with Docker-openSUSE-13.1. As of today
I have build the container box based on openSUSE 13.1. This system is able to
build images for the openSUSE distributions >= 13.1 as well as for
SLE11, SLE12 and RHEL6, RHEL7. Once you have downloaded the container
unpack the tarball. Inside of the tarball there is the real docker
container image which itself is also a tarball and needed for the
following docker import command

```
$ cat Docker-openSUSE-13.1-docker.*.tar.xz | docker import - kiwi-build-box:new
```

If you have completed this step you are ready for building contained :)

Flavour the kiwi image description to build with dice
=====================================================

If you build contained there is no need to have kiwi installed on the host
system because kiwi is part of the container and is called only there.
However a kiwi image description as well as some metadata how to run
the container is required as input data.

Select a kiwi template
======================

If you don't have a kiwi description select one from the templates
Let's use an openSUSE 13.1 JeOS as example:

```
$ rsync -zavL /usr/share/kiwi/image/suse-13.1-JeOS /tmp/
```

Add a Dicefile to your description
==================================

The Dicefile is the configuration file for the dice buildsystem. All it needs
to know is the location and user of the ssh key in order to be able to access the container.

```
$ vi /tmp/suse-13.1-JeOS/Dicefile

Dice.configure do |config|
  config.ssh_user = "vagrant"
  config.ssh_private_key = File.join(ENV["HOME"], ".dice/key/vagrant")
end
```

Add Vagrantfile to your description
===================================

Once you call dice to build the image it will call vagrant to bring up the
container. In order to allow vagrant to do this we have to tell vagrant that
is should use docker for this task and the parameters how to run the container

```
$ vi /tmp/suse-13.1-JeOS/Vagrantfile

VAGRANTFILE_API_VERSION = "2"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.provider "docker" do |d|
    d.image = "kiwi-build-box:new"
    d.create_args = ["-privileged=true", "-i", "-t"]
    # start the sshd in foreground to keep the container in running state
    d.cmd = ["/usr/sbin/sshd", "-D"]
    d.has_ssh = true
  end
end
```

Now you are done and ready to build

Finally build the image
=======================

```
dice build /tmp/suse-13.1-JeOS
dice status /tmp/suse-13.1-JeOS
```
