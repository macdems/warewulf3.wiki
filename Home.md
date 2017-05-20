# Notes on modifying Warewulf fo support Ubuntu:

## Solved issues

* `/sbin/init` problem (broken link in chroot)

* SSH not supporting RSA1 keys

## Remaining issues

* `apt` complains that the kernel package does not support non-PAE kernels.
  Missing `/proc/cpuinfo` in VNFS chroot. Possible solution (are all these mounts necessary?):

      #!/bin/bash
      mount -o bind /proc proc
      mount -o bind /sys sys
      mount -o bind /dev dev
      chroot .
      umount proc sys dev

  How about just `mount -tproc none ./proc` or using `schroot`?

* Locales not generated.

  Do the following commands after chroot'ing:

      locale-gen en_US.UTF-8  # adjust for your needs.
      dpkg-reconfigure locales

  `/usr/share/locale` must be hybridized.

  Run the above in chroot, fix locale, and then run `apt-get install -f`
  to complete installation of the kernel packages and anything else
  held up as a result.

* Some systemd services will not get configured in the VNFS chroot.
  The potential workaround there, according to Jason, is to run:

      systemd-machine-id-setup

  which generates the `/etc/machine-id file`. Probably it needs to be done
  after you chroot. The question is whether this can be done once of each
  provisioned node needs different id.

# Notes on making Ubuntu package

TODO