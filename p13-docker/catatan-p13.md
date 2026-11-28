# Praktikum P13 - Perbandingan VM dan Container

VM: so26-2510501020-a | Ubuntu Server 26.04 LTS | VirtualBox (systemd-detect-virt: oracle)
Kernel VM: 7.0.0-38-generic | Docker 29.1.3 (dipasang dengan izin dosen/asisten)

## Baseline VM (idle)
- RAM: total 1.6Gi, used 351Mi, available 1.3Gi
- Disk /: 35G, terpakai 5.9G (19%)
- Jaringan: enp0s3 NAT 10.0.2.15, enp0s8 Host-Only 192.168.56.101

## Hasil Docker
- docker info: storage driver overlayfs, cgroup v2 (driver systemd), runtime runc
- Kernel Version di docker info = 7.0.0-38-generic, sama dengan kernel VM (shared kernel)
- hello-world: real 6.678s (dengan pull image), 1.588s (tanpa pull)
- nginx startup: real 1.031s, curl localhost:8080 -> HTTP/1.1 200 OK
- docker stats web-test (tanpa limit): CPU 0.01%, MEM 3.68MiB / 1.604GiB, PIDS 3

## Rancangan SysGuard-Lab (Milestone 3)
- Nginx dengan --memory 256m --cpus 0.5, port 8081, volume read-only
- Bukti: MEM 3.613MiB / 256MiB, Memory=268435456, NanoCpus=500000000
- curl localhost:8081 menampilkan konten dari volume

## Kegagalan terkontrol
- docker: command not found (Docker belum terpasang) -> dicatat, dipasang dengan izin
- docker ps tanpa sudo -> permission denied pada docker.sock
- pull nginx:tag-tidak-ada -> not found (tag salah)
- pull registry.invalid/nginx:latest -> no such host (simulasi, DNS)

## Cleanup
- docker rm -f web-test web-limit, folder uji dihapus
- docker ps -a kosong; curl localhost:8080 gagal (Connection refused)
