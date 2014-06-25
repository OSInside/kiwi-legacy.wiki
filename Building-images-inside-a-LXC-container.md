Motivation
===========

sometimes it makes sense to build the image not directly on the host system but inside a container which to some degree protects the build from the host and also establishes a proper build environment to successfully build the image with regards to tools required to do this job. One scenario where this makes sense is if your host system does not provide tools required to build the image. For example you want to build a SLES11 image on a SLES12 build host using the old legacy grub bootloader because it is the standard on SLES11 but it was dropped on SLES12. You will have a very hard time to get deprecated tools back on your host system and you most likely don't want to taint your build host with tools you only need to build an image for an older distribution.

Container solution
===================

Beside the way to build in a full virtual system there is also the possibility to use linux containers. The container approach allows a bit more flexibility accessing the build results and does require less system resources. The suggested solution here is based on the libvirt LXC implementation. Thus make sure you have the following packages installed on your build host:

- libvirt >= 1.2.5
- libvirt-daemon >= 1.2.5
- libvirt-daemon-lxc >= 1.2.5
- libvirt-daemon-driver-lxc >= 1.2.5

Host setup
==========

Once your host has the relevant libvirt software installed it's required to run the libvirt daemon and the default bridge network setup to allow access to the network from inside the container.

```
systemctl start libvirtd.service
virsh net-start default
```

There is not more you need to setup on your build host

Build a container
=================

All you need to run a container is the root filesystem of the container. In this example we need a sles11 root filesystem which includes kiwi and a default dhcp network setup. We assume an environment which allows to setup the network via dhcp. If this is not the case one can change the network setup manually in the newly created root filesystem afterwards. As a base we use the suse-SLE11-JeOS description provided by the kiwi-templates package

```
kiwi --prepare suse-SLE11-JeOS \
     --root /tmp/container.sles11.rootfs \
     --add-package kiwi \
     --add-package kiwi-templates \
     --add-package kiwi-desc-vmxboot \
     --add-package kiwi-desc-isoboot \
     --add-package kiwi-desc-oemboot \
     --add-package kiwi-desc-netboot
```

if kiwi is installed on your build host and the host provides all relevant tools to bootstrap a sle11 rootfs the above call can be done on your build host. Alternatively you can build the sle11 rootfs somewhere else and provide it to the build host. With regards to SLE12 we already know that the rpm database is incompatible with the database format on SLE11. The necessary db45 tools to perform a dump/reload by kiwi are not available on SLE12. Thus in this case you might want to use an openSUSE host to build the sle11 rootfs and distribute it.

If some software is missing and you need to install more packages into the container rootfs this can be done with kiwi as follows:

```
kiwi --upgrade /tmp/container.sles11.rootfs --add-package <some-package>
```

if you need to change a configuration in the container rootfs this can be done by a chroot as follows:

```
chroot /tmp/container.sles11.rootfs /bin/bash
  ==> vi <some-config-file>
```


Container domain
================

Given the container rootfs has everything we need to build with kiwi inside we now need to setup everything for the start of the container. In order to run a container you need to provide a libvirt domain configuration. Among other parts the two most important settings are:

- binding of /tmp/container.sles11.rootfs to / inside the container
- binding of /tmp to /tmp inside the container

With the last binding we make sure all data written to /tmp inside the container is directly
accessible in /tmp outside of the container. We use this when we call kiwi inside the container
with the --destdir option set to a path in /tmp
```
<domain type='lxc'>
  <features>
    <capabilities>
      <mknod state="on"/>
    </capabilities>
  </features>
  <name>sles11</name>
  <memory>32768</memory>
  <os>
    <type arch='x86_64'>exe</type>
    <init>/bin/bash</init>
  </os>
  <vcpu>1</vcpu>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_crash>destroy</on_crash>
  <devices>
    <emulator>/usr/lib64/libvirt/libvirt_lxc</emulator>
    <filesystem type='mount'>
      <source dir='/tmp/container.sles11.rootfs'/>
      <target dir='/'/>
    </filesystem>
    <filesystem type='mount'>
      <source dir='/tmp'/>
      <target dir='/tmp'/>
    </filesystem>
    <interface type='network'>
      <source network='default'/>
    </interface>
    <console type='pty' />
  </devices>
</domain>
```

Create a file with that content at your preferred place, e.g /tmp/container.domain.xml and call the following command as user root to run the container and access the shell it executes according to the domain setup above:

```
virsh -c lxc:/// create /tmp/container.domain.xml
virsh -c lxc:/// console sles11
```

Build inside the container
===========================

After the virsh console command you are inside the container and can proceed building an image. A few steps to actually call kiwi are needed in the console before:

```
# inside lxc:console

export PATH=/usr/bin:/sbin:/usr/sbin:/bin
export HOME=/root
# need at least some loop device nodes, could also be created manually
mount -t devtmpfs devtmpfs /dev
rcnetwork start
kiwi --build suse-SLE11-JeOS --type vmx \
     --dest-dir /tmp/myimage \
     --logfile terminal
```

Leaving the container
=====================

According to the domain setup above you can leave and auto destroy the container by exiting the shell initially started or you can enter the command:

```
virsh -c lxc:/// destroy sles11
```

Accessing build results
========================

The result of the build with regards to the kiwi command called inside the container and our container domain setup is directly accessible in:

```
/tmp/myimage
```

on the host (outside of the container)


Automate the build process
==========================

In the example above we manually entered the container console and called the needed commands to build the image. In order to control the call without accessing the lxc console the following steps are needed:

- write a small wrapper script around the kiwi call:

  ```
  vi /tmp/container.sles11.rootfs/usr/sbin/kiwi_lxc

  #!/bin/bash
  export PATH=/usr/bin:/sbin:/usr/sbin:/bin
  mount -t devtmpfs devtmpfs /dev
  rcnetwork start
  sleep 5
  kiwi $@
  ecode=$?
  rcnetwork stop
  sleep 5
  umount /dev
  exit $ecode
  ```

- call kiwi using virsh commands

  ```
  virsh -c lxc:/// create /tmp/container.domain.xml
  virsh -c lxc:/// lxc-enter-namespace sles11 --noseclabel -- \
      /usr/sbin/kiwi_lxc \
       --build suse-SLE11-JeOS --type vmx \
       --destdir /tmp/myimage \
       --logfile terminal
  virsh -c lxc:/// destroy sles11
  ```