# Quick how to run a PowerNV QEMU guest

Some years ago, Benjamin Herrenschmidt pushed a QEMU tree on github 

https://github.com/ozbenh/qemu/

adding a new PowerPC platform. PowerNV (as Non-Virtualized) is the
"baremetal" platform using the OPAL firmware. It runs Linux on IBM and
Open Power systems and it can be used as an hypervisor OS, running KVM
guests, or simply as a host OS.

The QEMU tree Benjamin has pushed is mostly used to test  [skiboot](http://github.com/open-power/skiboot), a
component of OPAL, as a part of a regression testsuite. It is also quite useful for distro development, especially when you can't access real hardware to test your code on the host.

Below is a port of this work on a recent version of QEMU adding support for PHB3 (POWER8) and initial support for the POWER9 processor. 

### GitHub branches 

clone and compile :

    https://github.com/legoater/qemu/tree/powernv-2.12	(stable branch with PHB3)

    https://github.com/legoater/qemu/tree/powernv-3.0	(wip branch + power9)

### Firmware images

to boot, get a skiroot kernel and rootfs. You can find them on the OpenPOWER build site :

    https://openpower.xyz/job/openpower-op-build/distro=ubuntu,target=palmetto/lastSuccessfulBuild/artifact/images/

or use these OpenPOWER palmetto v1.20 images [zImage.epapr](http://www.kaod.org/openpower/qemu/zImage.epapr) and [rootfs.cpio.xz](http://www.kaod.org/openpower/qemu/rootfs.cpio.xz) files.

### Running QEMU

#### branch ```powernv-2.12``` 

the PHB3 model provides a default PCI layout and you can simply use :

```
drive=./fedora28-ppc64le.qcow2
qemu-system-ppc64 -m 2G -machine powernv \
        -cpu POWER8 -smp 2,cores=2,threads=1 -accel tcg,thread=multi \
	-device virtio-net,netdev=netdev0,disable-modern=false \
	-netdev user,id=netdev0,hostfwd=::20022-:22,hostname=pnv \
	-device virtio-blk,drive=drive0,disable-modern=false \
	-drive file=${drive},if=none,id=drive0 \
	-device ipmi-bmc-sim,sdrfile=./palmetto-SDR.bin,fruareasize=256,frudatafile=./palmetto-FRU.bin,id=bmc0 \
	-device isa-ipmi-bt,bmc=bmc0,irq=10 \
	-kernel ./zImage.epapr  \
	-initrd ./rootfs.cpio.xz \
	-nographic -nodefaults
```
  The files [palmetto-SDR.bin](http://www.kaod.org/openpower/qemu/palmetto-SDR.bin) and [palmetto-FRU.bin](http://www.kaod.org/openpower/qemu/palmetto-FRU.bin) define a Sensor Data Record repository and a Field  Replaceable  Unit inventory for the BMC simulator used in QEMU.

  NOTE about using virtio:

  There's a bug (yet to investigate) that prevents virtio devices to
  guess the endianness of the guest. As a consequence, legacy virtio
  devices are always considered to run big-endian, but the skiroot
  kernel runs little-endian, so the driver will fail.

  The solution is to use virtio 1.0 devices because they always run
  little-endian per specification. This is achieved with the
  disable-modern=false property, that can be passed to any instance
  of any virtio device type. It is also possible to pass this property
  to all instances of a given class with:

```
    -global virtio-blk-pci.disable-modern=false
```

#### branch ```powernv-3.0``` 

things are little more complex because the PHPB3 model got a serious refresh to fit QEMU's best practices. Three PHBs are initialized per chip but no default PCI layout is provided (This is to be compatible with libvirt). One PCI device can be added on any of the available PCIe slots using command line options such as :
```
  -device e1000,netdev=net0,mac=C0:FF:EE:00:00:02,bus=pcie.0,addr=0x0
  -netdev bridge,id=net0,helper=/usr/libexec/qemu-bridge-helper,br=virbr0,id=hostnet0

  -device megasas,id=scsi0,bus=pcie.0,addr=0x0
  -drive file=$disk,if=none,id=drive-scsi0-0-0-0,format=qcow2,cache=none
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=2
```

Here is a full example with two different storage controllers on different PHBs, each with a disk, the second PHB is empty :
   
``` 
qemu-system-ppc64 -m 2G -machine powernv \
  -cpu POWER8 -smp 2,cores=2,threads=1 -accel tcg,thread=multi \
  -kernel ./zImage.epapr -initrd ./rootfs.cpio.xz -bios ./skiboot.lid \
  \
  -device megasas,id=scsi0,bus=pcie.0,addr=0x0 \
  -drive file=./rhel7-ppc64le.qcow2,if=none,id=drive-scsi0-0-0-0,format=qcow2,cache=none \
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=2 \
  \
  -device pcie-pci-bridge,id=pcie.3,bus=pcie.1,addr=0x0 \
  \
  -device ich9-ahci,id=sata0,bus=pcie.3,addr=0x1 \
  -drive file=./ubuntu-ppc64le.qcow2,if=none,id=drive0,format=qcow2,cache=none \
  -device ide-hd,bus=sata0.0,unit=0,drive=drive0,id=ide,bootindex=1 \
  -device e1000,netdev=net0,mac=C0:FF:EE:00:00:02,bus=pcie.3,addr=0x2 \
  -netdev bridge,helper=/usr/libexec/qemu-bridge-helper,br=virbr0,id=net0 \
  -device nec-usb-xhci,bus=pcie.3,addr=0x7 \
  \
  -device ipmi-bmc-sim,sdrfile=./palmetto-SDR.bin,fruareasize=256,frudatafile=./palmetto-FRU.bin,id=bmc0 \
  -device isa-ipmi-bt,bmc=bmc0,irq=10 \
  \
  -drive file=./palmetto.pnor,format=raw,if=mtd \
  \
  -serial mon:stdio -nographic -nodefaults


```

### NVRAM 

Models for the SIO and LPC2AHB device of the Aspeed SoC were recently plugged into the PowerNV machine, use a mtd drive to add a PNOR to the machine (and get a NVRAM) : 

```
-drive file=./palmetto.pnor,format=raw,if=mtd
```
