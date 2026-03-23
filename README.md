# OpenWrt Custom zRAM Allocation (TP-Link Archer A9)

Este repositorio documenta un workaround técnico para forzar y persistir una partición de **zRAM de 128MB** en un router TP-Link Archer A9 v6 corriendo OpenWrt 24.10.x. 

## Objetivo
Optimizar el uso de memoria en dispositivos con recursos limitados (128MB de RAM física) para soportar servicios de red de alta demanda como **DNS over HTTPS (DoH)**, **Smart Queue Management (SQM/CAKE)** y servidores locales de baja latencia (homelab), previniendo escenarios de Out-Of-Memory (OOM).

## El Problema
En ciertas compilaciones de OpenWrt, el paquete estándar `zram-swap` falla al inicializar a través de sus scripts nativos en `/etc/init.d/`, asignando un bloque por defecto menor al deseado o no logrando configurar los parámetros definidos en UCI.

## La Solución
Se eludió el demonio estándar interactuando directamente con el kernel a través de `sysfs` (`/sys/block/zram0/`) e inyectando las directivas directamente en el script de arranque local (`/etc/rc.local`) para garantizar la persistencia tras cada reinicio (Cold Boot).

## Despliegue

El script provisto en `install_zram_openwrt.txt` automatiza los siguientes pasos:
1. Instala el módulo base `kmod-zram` (vía `zram-swap`).
2. Ajusta el `vm.swappiness` a **80** en `sysctl.conf` para que el kernel sea más agresivo al mover procesos inactivos al swap comprimido, liberando RAM real para el enrutamiento de red.
3. Desactiva cualquier bloque zRAM genérico previo.
4. Resetea el dispositivo `/dev/zram0`.
5. Asigna **134217728 bytes** (128MB exactos) de capacidad virtual.
6. Formatea el bloque y lo activa como swap principal.

## Verificación de Estado

Una vez aplicado, el comando `free -m` debería reflejar la nueva capacidad de forma inmediata:

```text
              total        used        free      shared  buff/cache   available
Mem:         121148       36160       59000         236       25988       47304
Swap:        131068           0      131068
