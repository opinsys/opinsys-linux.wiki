# Welcome to the Opinsys kernel wiki

This wiki describes how Opinsys maintains and builds kernels.

First, there are some rules how the repository is managed:

- Master branch follows Torvald's master branch. Do not commit anything
  to master.

- Other branches are volatile: they can be rebased or deleted at any
  time.

- Releases are tagged.

Opinsys systems sports two different kernel branches: *mainline-based* kernels
and *Ubuntu-based* kernels. Mainline-based kernels follow the stable
repository from kernel.org and Ubuntu-based kernels follow Ubuntu's
kernel repositories.

Kernel releases are always tagged and tag names follow upstream
tag name schemes.

For mainline-based kernels, tag names are of format
`vVERSION.PATCHLEVEL.MINOR.EXTRAVERSION`. For example the first
kernel release based on stable kernel `v4.0.6` must be tagged as
`v4.0.6.opinsys1`. The second kernel release based on `v4.0.6` must be
tagged as `v4.0.6.opinsys2`, etc. `EXTRAVERSION` must reset when the
base version is updated.

Ubuntu-based kernels are tagged in similar fashion. For example a kernel
release based on `Ubuntu-3.13.0-55.94` must be tagged as
`Ubuntu-3.13.0-55.94.opinsys1` and so on.

Examples below describe the most common tasks with both types of
kernels.

## How to create a new mainline-based kernel release

This example shows how to create a new release on top of a stable
mainline kernel release.

Run:

    git clone https://github.com/opinsys/opinsys-linux.git
    cd opinsys-linux
    git remote add stable git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
    git fetch stable
    git checkout v4.0.6
    # Cherry pick/commit anything you want on top of it
    edit opinsys.config.i386 # Update/create the default configuration
    edit Makefile # EXTRAVERSION = .opinsys1
    git commit Makefile opinsys.config.i386
    git tag v4.0.6.opinsys1

## How to build mainline-based kernels

Run:

    git clone https://github.com/opinsys/opinsys-linux.git
    cd opinsys-linux
    git checkout v4.0.6.opinsys1
    # Configure to meet your requirements.
    make -j$(nproc) deb-pkg INSTALL_MOD_STRIP=1 KCONFIG_CONFIG=opinsys.config.$(dpkg-architecture -qDEB_BUILD_ARCH)

## How to create a new Ubuntu-based kernel release

Because Ubuntu uses special tools for managing their kernel releases,
you need to fetch and configure those tools as well:

    git clone git://kernel.ubuntu.com/ubuntu/kteam-tools.git
    cp -n kteam-tools/maintscripts/doc/example-kteam.rc "${HOME}/.kteam.rc"
    edit "${HOME}/.kteam.rc"

Then, to create a new release on top of Ubuntu kernel release, run:

    git clone https://github.com/opinsys/opinsys-linux.git
    cd opinsys-linux
    git checkout Ubuntu-3.13.0-55.94
    fakeroot debian/rules clean
    "${HOME}/kteam-tools/maintscripts/maint-startnewrelease" --local
    # Cherry pick anything you want on top of it
    # To edit configuration, edit files under debian.master/config, run debian/rules updateconfigs and commit.
    fakeroot debian/rules insertchanges
    edit debian.master/changelog # Set version, release, comments and author
    git commit debian.master/changelog
    git tag Ubuntu-3.13.0-55.94.opinsys1

## How to build Ubuntu-based kernels

Run:

    git clone https://github.com/opinsys/opinsys-linux.git
    cd opinsys-linux
    git checkout Ubuntu-3.13.0-55.94.opinsys1
    fakeroot debian/rules clean
    DEB_BUILD_OPTIONS=parallel=$(nproc) AUTOBUILD=1 NOEXTRAS=1 skipabi=true skipmodule=true fakeroot debian/rules binary-generic binary-headers
