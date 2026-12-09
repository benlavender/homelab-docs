<h1 align="center">
   <img src="./images/arch.png" width="300px" />
   <br>
   <br>
      Custom kernels on Arch Linux
   <br>
</h1>

> ❕ **Notes:**
> - Use a separate directory for kernel builds.
> - Do not run builds as root.
> - Ensure at least the `base-devel` package is installed.

## Methods:

There is two ways to build and use custom kernels on Arch Linux:

1. Build a kernel using the Arch Linux build packages (PKGBUILD) along with the pre-built [`linux`](https://archlinux.org/packages/?name=linux) package.
2. Build a kernel the standard method.

### Traditional method:

1. 





### Arch build system:

> ❕ **Note:** Requires both `base-devel` and `devtools` packages.

1. Create a build directory if required and check in:

```bash
mkdir <dir>
cd <dir>
```

2. Download the Arch Linux kernel build files over HTTPS to the current directory:

```bash
pkgctl repo clone --protocol=https linux
```

3. This is when we can add custom files/modules/patches to the kernel. 

4. Check into the `linux` directory:

```bash
cd linux
```


