## Installation

### Prerequisites

- A PC with at least 4 GB RAM
- A USB drive (8 GB+) or a VM (VirtualBox / QEMU)
- The latest FoamyOS image from [Releases](https://github.com/devcodeww1/FoamyOS/releases)

### Download

1. Go to [github.com/devcodeww1/FoamyOS/releases](https://github.com/devcodeww1/FoamyOS/releases)
2. Download the latest image (`.qcow2` or `.iso`)

### Install to USB

```bash
# Identify your USB drive (e.g., /dev/sdX)
lsblk

# Write the image to the USB
sudo dd if=foamyos.iso of=/dev/sdX bs=4M status=progress
sync   