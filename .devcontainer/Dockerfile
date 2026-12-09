FROM oraclelinux:9

# Install paket dasar administrasi RHEL / Oracle Linux 9 tanpa weak deps agar cepat
RUN dnf -y install --setopt=install_weak_deps=False \
    sudo \
    vim \
    nano \
    curl \
    wget \
    net-tools \
    iproute \
    procps-ng \
    findutils \
    passwd \
    less \
    tar \
    gzip && \
    dnf clean all

# Buat user latihan dengan akses sudo tanpa password
RUN useradd -m -s /bin/bash peserta && \
    echo "peserta ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Salin materi latihan ke home user peserta
COPY materi/latihan-awal.txt /home/peserta/latihan-awal.txt
RUN chown peserta:peserta /home/peserta/latihan-awal.txt

USER peserta
WORKDIR /home/peserta
