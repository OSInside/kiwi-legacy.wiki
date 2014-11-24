Motivation
==========

Booting over the network requires a dhcp server to hand over a loader
suitable for the firmware of the network client. While there are still
many machines with legacy BIOS firmware the pxe loader pxelinux.0 on
linux is still useful and has its authority.

With EFI and also the pushing to secure boot a BIOS replacement will make
its way to the market. This also has an impact how a network client can
boot if the firmware is EFI.

This article describes how to setup a network boot environment which
works for EFI netboot clients and how to test it using a virtual client
if no real EFI client is available

I assume all the necessary preparations to netboot a BIOS based client
have all been done and are working. Thus the article describes the
required changes

Creation of a netboot grub2 config file
=======================================

In order to support EFI boot we use the grub2 bootloader and create
an efi image containing an embedded configuration file and all required
modules


```
cd /srv/tftpboot
mkdir -p boot/grub
vi boot/grub/grub.cfg

----start----
set timeout=5

menuentry 'Linux diskless' --class os {
     insmod net
     insmod efinet
     insmod tftp
     insmod gzio
     insmod part_gpt
     insmod efi_gop
     insmod efi_uga

     # dhcp, tftp server in my network
     set net_default_server=192.168.100.2

     # auto dhcp setup did not work for me, no idea why
     # net_bootp

     # ok let's assign a static address for now
     net_add_addr eno0 efinet0 192.168.100.9

     echo 'Network status: '
     net_ls_cards
     net_ls_addr
     net_ls_routes

     echo 'Loading Linux ...'
     linux (tftp)/boot/linux

     echo 'Loading initial ramdisk ...'
     initrd (tftp)/boot/initrd
}

----end----
```

Create a standalone (static) efi image
=======================================

The static efi image represents the former pxelinux.0 loader and must
be a static efi image which can be just called by EFI. The machine
you run the following command on has to provide the grub2 efi modules
and tools

```
cd /srv/tftpboot
grub2-mkstandalone \
  -d /usr/lib/grub2/x86_64-efi/ \
  -O x86_64-efi \
  --fonts="unicode" \
  -o bootx64.efi \
boot/grub/grub.cfg
```

Update the DHCP server config
=============================

The DHCP server now has to deliver our static efi image. Therefore
the config needs to be adapted. I normally use dnsmasq which means
the following change in dnsmasq.conf

```
dhcp-option=option:Bootfile-name,"/srv/tftpboot/bootx64.efi"
```

Test booting with a virtual network client
==========================================

If you do not have a real EFI network client at hand you can use qemu
with a virtual EFI firmware as follows:

* make sure you have qemu-ovmf-x86_64 installed

```
/usr/bin/qemu-kvm -bios /usr/share/qemu/ovmf-x86_64.bin \
  -device virtio-net-pci,romfile=,netdev=mynet0,mac=00:12:34:56:78:9a \
  -netdev tap,ifname=tun2,script=/etc/qemu-ifup,id=mynet0 \
  -m 1024
```

This will boot the client using EFI as firmware and due to the empty romfile
it will reach out to the network and ask the dhcp server for the nextfile
to load which will be our bootx64.efi which is then loaded via tftp

In order to have a route to the network I normally let every virtual client
connect to a primary bridge. If you are using the same setup the following
/etc/qemu-ifup script is enough:

```
#!/bin/sh
ifconfig $1 up
brctl addif br0 $1
```

if your setup is different make sure the client has access to the DHCP
server and can download data via tftp.

Some words on the TFTP server
=============================

Unfortunately I ran into some trouble when using atftp as the server to
provide the boot data. I think this is because of errors in the grub2
tftp module because the EFI firmware and also pxelinux.0 has no problems
in that area

Once EFI has loaded our bootx64.efi the download of the kernel and the
initrd is done by the tftp grub2 module embedded into bootx64.efi.
I received timeout errors when loading the initrd and thought it could
be fixed by setting appropriate blocksize configuration in atftp but
this did not work for me. I admit I did not debug any further here and
just give the old in.tftp a try which solved it for me:

```
in.tftpd -L -p -u tftp -s /srv/tftpboot -vvv
```

actually I think this is just a workaround and it should also work
with atftp. maybe newer versions of grub2 already fixed this part.
I also found out that loading through grub2 is much slower than loading
the same via pxelinux.0




