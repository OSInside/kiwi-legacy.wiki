# Vagrant
vagrant is a nice framework to implement consistent testing work environments based on virtualisation technologies. In order to run a system vagrant needs so called boxes. A box is a tarball containing a virtual disk image and some metadata. If you need customized boxes you need to create them somehow. There is e.g veewee which builds boxes based on autoyast

With kiwi there is an alternative way to create a box. One advantage is that you can use the image description inside of the opensuse buildservice which allows maintenance and distributing of boxes. For the description  the following parts needs to be setup

```
<type image="vmx" ... format="vagrant">
  <vagrantconfig provider="libvirt" virtualsize="16"/>
</type>
```