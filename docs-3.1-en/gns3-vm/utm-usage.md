---
title: How to use GNS3 VM with UTM (Apple Silicon)
---

# How to use GNS3 VM with UTM

Run the ARM64 GNS3 VM on an Apple Silicon Mac with [UTM](https://mac.getutm.app/). The UTM image is a preconfigured virtual machine, so you do not need to install Linux or create and attach virtual disks yourself.

:::warning Experimental support

The ARM64 GNS3 VM is experimental. Appliance compatibility and performance differ from an Intel or AMD GNS3 server. See [ARM64 limitations and considerations](#arm64-limitations-and-considerations) before choosing images for your labs.

:::

## Before You Start

- An Apple Silicon Mac with an M3 or newer chip, running macOS 15.0 or later, and enough free memory and disk space for the VM and your labs.
- [UTM installed](https://mac.getutm.app/) using the Apple Virtualization backend, which is enabled by default starting in UTM v4.6.
- The UTM ARM64 VM archive for your GNS3 3.1 version, named `GNS3.VM.UTM.ARM64.<version>.tar.xz`, from the [GNS3 VM releases](https://github.com/GNS3/gns3-vm/releases).

## Step 1: Extract and Open the VM

1. Extract the downloaded archive in Finder. Alternatively, in Terminal, change to the directory containing the archive and run:

   ```bash
   tar -xJf GNS3.VM.UTM.ARM64.<version>.tar.xz
   ```

   Replace `<version>` with the version in the downloaded filename. Extraction creates a `GNS3 VM.utm` bundle.

2. Double-click `GNS3 VM.utm` to open it in UTM. The bundle contains the VM configuration and both virtual disks; there is no need to import the disks separately.

![GNS3 VM in UTM](/img/gns3-vm/utm/01-gns3vm-in-utm.png)

3. Keep the VM bundle and its disks available to UTM. Do not delete the bundle after opening it.

## Step 2: Start the VM

1. Select **GNS3 VM** in UTM and start it.
2. Wait for the VM to boot, then note the IP address displayed in its console.
3. Check that `KVM support available: True` is displayed in the console. If it is not, check that your Mac supports hardware acceleration.

![GNS3 VM running with UTM](/img/gns3-vm/utm/02-gns3vm-running-with-utm.png)

The supplied VM is configured with 4 GB of memory and a shared (NAT) network adapter. If your labs need more memory, shut down the VM before changing its settings in UTM. Ensure that the Mac has enough memory left for macOS and other applications.

## Step 3: Connect to GNS3

On the Mac, open a browser and visit `http://gns3vm.local` or alternatively `http://<IP address>`, replacing `<IP address>` with the address shown in the VM console. Log in to the Web UI with the default username `admin` and password `admin`, and change the default password before exposing the server to other users or networks.

If the Web UI does not open, check that the VM has finished booting, that its network adapter is enabled, and that you are using the current console IP address. Check the Mac's firewall and any VPN settings if the address is still unreachable. You can also perform a ping test from inside the GNS3 VM.

## ARM64 limitations and considerations

### Docker

Use images that support `linux/arm64`. An image available only for `linux/amd64` cannot run on the ARM64 VM, you will see an error similar to the following if this is the case:

![Docker image that cannot run on ARM64](/img/gns3-vm/utm/03-docker-image-not-arm64-ready.png)

### QEMU appliances

Many network appliance images target x86. Running them on ARM requires emulation and may be slow.

Currently, a limited number of [Qemu appliances are available for ARM64](https://github.com/GNS3/gns3-registry/blob/master/docs/arm64-qemu-appliances.md). More network vendors have started to release ARM64 versions of their network OSes but many are still x86-only.

Appliances that have ARM images available show `(arm64)` or `(aarch64)` in their description. For example with the FRR appliance:

![Installing a Qemu appliance for ARM64](/img/gns3-vm/utm/04-install-qemu-appliance-arm64.png)

It is possible to install a Qemu appliance that does not have an ARM64 image however as previously mentioned running it will require emulation which depending on the appliance may be fast enough or totally unusable... A warning indicating that emulation is being used will be shown in the notifications once the node is started. For example with IOSv-L2:

![Running an emulated Qemu node](/img/gns3-vm/utm/05-running-qemu-node-not-arm64-ready.png)

### IOU (IOS-on-UNIX)

Cisco IOU images typically target x86 and do not run natively on ARM64. They run emulated on the ARM64 GNS3 VM (using Qemu User Emulation) which should be enough for testing or learning purposes.

### VPCS

VPCS is compiled for ARM64. You can use VPCS nodes in your labs without any issues.

```bash
gns3@gns3vm:~$ file /usr/bin/vpcs 
/usr/bin/vpcs: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, BuildID[sha1]=2403ecb5c20e3f8264d0bafa15c022dd6e7b6759, for GNU/Linux 3.7.0, stripped
```

### Dynamips

Dynamips now supports ARM64 since version v0.2.26 (mips64 to aarch64 and ppc32 to aarch64 dynamic recompilers have been added) and it is no longer necessary to run Dynamips without its Just-In-Time (JIT) dynamic recompilation engine, forcing it to emulate MIPS CPU instructions via standard software interpretation. This means that IOS images should run much faster on the ARM64 GNS3 VM than they did previously.
