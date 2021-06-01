This tutorial will guide you in the process of creating and adding a new package to GLUED OS. We will use the [x264](https://download.videolan.org/x264/snapshots/) package as an example. In order to configure and build the new package we will need a valid toolchain in place, in this tutorial we are going to use the system _**lctr-rpi4**_.

# Creating rules for a cross-compiled package

# Adding rules to a system for a cross-compiled package

# Create a valid system toolchain

```sh
./mkconfig.bash template
./mksystem.bash lctr-rpi4/template.bash 
```

