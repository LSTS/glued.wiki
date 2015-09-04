This tutorial will guide you in the process of adding a new package to GLUED. We will use the [GNU Hello](https://www.gnu.org/software/hello/) package as an example. In order to configure and build the new package we will need a valid toolchain in place, in this tutorial we are going to use the system _**qemu-i686**_.

# Create a valid system toolchain

```sh
./mkconfig.bash qemu-i686
./mksystem.bash qemu-i686/qemu-i686.bash 
```

# Adding rules for a cross-compiled package

