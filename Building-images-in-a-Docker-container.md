Motivation
==========

When building images issues like the following could appear:

* Required root permissions are not available
* Required changes to the build hosts are not acceptable
* The build environment is not suitable for the image building
* There is no control structure which allows to ask if a new build is required

If any of these apply to your project it's better to run the build
in a container. A container is an encapsulated environment which only
shares the Linux kernel and the device nodes with the host. If this
is still too much connection to the host system a build should happen in a
dedicated virtual or physical machine.

This short article describes how you can perform the build process in
a docker container using the dice containment build system for the kiwi image builder.

Preparation
===========

The following components are needed in order to build in a contained environment:

1. vagrant - a framework to run provision and control virtual machines
   and container instances
2. dice - a containment build system for kiwi
3. docker - a container manager based on LXC
4. docker-ready kiwi build containers


Installing vagrant
==================

Installing vagrant is well documented:
https://docs.vagrantup.com/v2/installation/index.html
At the time this article was written I used the vagrant
package: vagrant-1.6.5-1.x86_64. This step requires root permissions.

Installing and setting up dice
==============================

dice is available as packages in the buildservice project: http://download.opensuse.org/repositories/Virtualization:/Appliances .
( Source is available at https://github.com/schaefi/dice .)
In addition I recommend to install some kiwi templates to have an
image description template to build an image from.
The following commands require root permissions:

```
$ zypper in [appropriate-distro-from-Virtualization-Appliances]
$ zypper in dice kiwi-templates
```

Once installed, we need the default ssh key to allow access to the
container. Please note that this is **not** a secure key because the
private key is not protected, although this is normally not an issue for
locally run containers. The following should be done as the user
who is intended to build images and should not be root.

```
mkdir -p ~/.dice/key
cp -a /usr/share/doc/packages/dice/key/vagrant ~/.dice/key
```

Installing and setting up docker
================================

On openSUSE >= 13.1 and SLES12 docker is part of the distribution and
can easily be installed with zypper. The following command requires root
permissions:

```
$ zypper in docker
```

I don't recommend to use any older openSUSE or SLES distribution, or in
other words I did not test the mentioned components on older
distributions. 

Please make sure that the user who is intended to build images is a member 
of the docker group. The following command requires root permissons:

```
$ useradd -G docker builduser
```

You have to logout and login again to let this change become active.

Once this is done you need to setup the docker storage backend.
By default docker uses the device mapper to manage the storage for
the containers it starts. Unfortunately, this does not work if the
container is supposed to build images because it runs into conflicts 
with tools like kpartx which itself maps devices using the device mapper.

Fortunately, there is a solution for docker which allows us to use
_btrfs_ as the storage backend. In order to set this up perform the
following commands as root user:

```
$ qemu-img create /var/lib/docker-storage.btrfs 20g
$ mkfs.btrfs /var/lib/docker-storage.btrfs
$ mkdir -p /var/lib/docker
$ mount /var/lib/docker-storage.btrfs /var/lib/docker

$ vi /etc/fstab
/var/lib/docker-storage.btrfs /var/lib/docker btrfs defaults 0 0

$ vi /etc/sysconfig/docker
DOCKER_OPTS="-s btrfs"
```

Finally start the docker daemon:

```
systemctl restart docker
```

Download kiwi build box
=======================

In order to build in a contained environment docker has to start a
privileged system container. Such a container must be
imported before docker can use it. For the purpose of calling kiwi inside
the container I have built them as a service for customers here:
[KIWI-Build-Boxes](http://download.opensuse.org/repositories/Virtualization:/Appliances:/Images/images)

Download the .tar.bz2 file which starts with Docker-openSUSE-13.1 as the user
who is intended to build images. As of today I have built the container
box based on openSUSE 13.1. This system is able to build images for the
openSUSE distributions >= 13.1 as well as for SLE11, SLE12 and RHEL6,
RHEL7. Once you have downloaded the container unpack the tarball.
Inside of the tarball there is the real docker container image which
itself is also a tarball and needed for the docker import command.

Import kiwi build box
=======================

Importing images to docker is done by the following command which also
should be done as the user who is intended to build images:

```
$ cat Docker-openSUSE-13.1-docker.*.tar.xz |\
  docker import - kiwi-build-box:new
```

If you have completed this step you are ready for building in a contained environment :)

Building with dice
==================

If you build contained there is no need to have kiwi installed on the host
system: kiwi is part of the container and is only called there.
However, a kiwi image description and some metadata defining how to run
the container are required as input data.

Selecting a kiwi template
=========================

If you don't have a kiwi description select one from the templates
Let's use an openSUSE 13.1 JeOS as example:

```
$ rsync -zavL /usr/share/kiwi/image/suse-13.1-JeOS /tmp/
```

Adding a Dicefile
=================

The Dicefile is the configuration file for the dice buildsystem. All it needs
to know is the location and user of the ssh key in order to be able to access the container:

```
$ vi /tmp/suse-13.1-JeOS/Dicefile

Dice.configure do |config|
  config.ssh_user = "vagrant"
  config.ssh_private_key = File.join(ENV["HOME"], ".dice/key/vagrant")
end
```

Adding a Vagrantfile
====================

Once you call dice to build the image it will call vagrant to bring up the
container. In order to allow vagrant to do this we have to tell vagrant that
it should use docker for this task and the parameters how to run the container:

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

Now you are done and ready to build.

Building the image
==================

```
dice build /tmp/suse-13.1-JeOS
dice status /tmp/suse-13.1-JeOS
```