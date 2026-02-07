# Kernel Module versions
* DDK 1.9.2188537
* DDK 1.9.2253347
* DDK 1.10.2359475
* DDK 1.13.3341330
* DDK 1.14.3699939
* DDK 1.14.3759903
* DDK 1.14.3841212
* DDK 1.15.4564147
* DDK 1.17.4948957
* more: DDK 1.7.? https://launchpad.net/ubuntu/+archive/primary/+sourcefiles/cedarview-graphics-drivers/20120717-0ubuntu1/cedarview-graphics-drivers_20120717.orig.tar.gz

# Supported Chips
* Texas Instruments: OMAP3, OMAP4, OMAP5, AM335x, AM43xx, DRA7
* Ingenic: JZ4780 1.14.3841212
* Samsung
* Allwinner A

# potentially be supported
* Intel: CedarView (GMA 3600) DDK 1.13.3341330, 1.14.3759903, Poulsbo

# User-Space
* Texas Instruments: DDK 1.14.3699939, TI DDK 1.17.4948957
* Ingenic: DDK 1.14.3841212
* Intel: CedarView https://launchpad.net/ubuntu/precise/i386/cedarview-graphics-drivers/20120717-0ubuntu1

# DDK versions linearized
We have taken all different DDK versions and placed them into a single branch (based on[Linux 6.8-rc4) so that the development and changes become visible in git diffs:
https://github.com/openpvrsgx-devgroup/linux_openpvrsgx/commits/pvrsgx-history/
It does not compile and is intended for analyses of the code.
