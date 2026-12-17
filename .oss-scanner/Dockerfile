FROM registry.fedoraproject.org/fedora:44

# libnvme3 is not in Fedora yet
RUN dnf -y --setopt=install_weak_deps=False install dnf5-plugins \
    && dnf -y copr enable @storage/nvme-cli \
    && dnf clean all

# Build dependencies for the default plugins, tools, and Python bindings.
RUN dnf -y --setopt=install_weak_deps=False install \
        autoconf autoconf-archive automake gcc git glibc-devel libtool make pkgconf-pkg-config \
        cryptsetup-devel device-mapper-devel e2fsprogs-devel glib2-devel \
        gobject-introspection-devel json-glib-devel keyutils-libs-devel kmod-devel \
        libatasmart-devel libblkid-devel libbytesize-devel libfdisk-devel libmount-devel \
        libnvme3-devel libuuid-devel libyaml-devel ndctl-devel nss-devel parted-devel \
        python3-devel systemd-devel volume_key-devel \
    && dnf clean all

# Userspace dependencies for running the tests offline. Kernel modules and
# devices for the storage integration tests must come from the test VM.
RUN dnf -y --setopt=install_weak_deps=False install \
        btrfs-progs cryptsetup dbus-daemon device-mapper-multipath dosfstools \
        e2fsprogs exfatprogs f2fs-tools glibc-langpack-cs kmod lvm2 lvm2-dbusd mdadm \
        ndctl nilfs-utils nss-tools ntfsprogs nvme-cli nvmetcli python3-bytesize python3-dbus \
        python3-gobject-base python3-packaging python3-yaml smartmontools systemd-udev \
        targetcli udftools util-linux vdo volume_key xfsprogs \
    && dnf clean all

COPY . /src
WORKDIR /src

RUN ./autogen.sh \
    && CFLAGS="-O2 -g -fno-omit-frame-pointer" ./configure --without-gtk-doc \
    && make -j"$(nproc)"

# Run the tests that do not need block devices. Run python3 tests/run_tests.py
# for the full suite in a storage-capable VM with the required kernel modules,
# udev, and system and LVM D-Bus services.
RUN python3 tests/run_tests.py --include-tags nostorage \
    || echo "WARNING: libblockdev nostorage tests reported failures"
