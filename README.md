# Transferencia y montaje de un disco Linux en WSL

**Autor:** Héctor Ordás  
**Fecha:** 17/12/2026

## Objetivo

Transferir un disco virtual de 1 GiB desde Kali Linux a WSL, montar su partición EXT4 y comprobar que conserva el archivo `prueba.txt` con el contenido `hola`.

## 1. Preparación del disco en Kali

Se utilizó el disco secundario `/dev/sdb` de VirtualBox, con una tabla GPT y una partición `/dev/sdb1` formateada en EXT4. Se montó en `/mnt/datos`, se creó el archivo de prueba y se escribió el texto `hola` antes de desmontarlo.

## 2. Transferencia mediante SCP

Se recibió una imagen del disco en WSL utilizando SCP sobre SSH. La transferencia finalizó al 100 % (1024 MiB). Después se asoció la imagen a un dispositivo loop, se montó su partición en modo de solo lectura y se comprobó el contenido del archivo.

```bash
scp ciberseguridad@192.168.210.74:/home/ciberseguridad/disco.img ~/
sudo losetup --find --show --partscan ~/disco.img
lsblk -f
sudo mount -o ro,noload /dev/loop0p1 /mnt/datos
cat /mnt/datos/prueba.txt
```

![Transferencia por SCP y comprobación en WSL](Captura%20de%20pantalla%202026-12-17%20112628.png)

## 3. Transferencia directa mediante dd y SSH

Se utilizó un túnel SSH inverso para resolver la conectividad entre Kali y WSL. Desde WSL se estableció el túnel:

```bash
ssh -N -o ExitOnForwardFailure=yes -R 2222:localhost:22 ciberseguridad@192.168.210.74
```

En Kali se ejecutó el siguiente comando, sin utilizar SCP:

```bash
sudo dd if=/dev/sdb bs=4M status=progress | ssh -p 2222 hectorordas@localhost "cat > ~/disco.img"
```

El comando lee el disco completo y transmite sus bytes por SSH para crear `disco.img` en WSL. El resultado muestra 1.073.741.824 bytes copiados en aproximadamente 51,6 segundos.

![Transferencia del disco mediante dd y SSH desde Kali](Captura%20de%20pantalla%202026-12-17%20115216.png)

## 4. Comprobación en WSL

La evidencia muestra una sesión SSH aceptada desde localhost (debido al túnel), el archivo `disco.img` de 1 GiB, una partición EXT4 montada en modo de solo lectura y el contenido `hola`.

```bash
ls -lh ~/disco.img
lsblk -f
findmnt /mnt/datos
cat /mnt/datos/prueba.txt
```

![Registro SSH y comprobación del montaje en WSL](Captura%20de%20pantalla%202026-12-17%20113814.png)

En la última captura aparecen dos dispositivos loop. El punto de montaje mostrado es `/dev/loop0p1`. Para comprobar inequívocamente su asociación con la imagen más reciente se puede ejecutar `sudo losetup -j ~/disco.img` y contrastar el resultado con `findmnt /mnt/datos`.

## Conclusión

Se documentan dos métodos de transferencia: SCP y la transmisión directa del disco mediante `dd` sobre SSH. Las evidencias muestran la recepción de una imagen de 1 GiB y el acceso al archivo de prueba en WSL. No se aporta una comparación de hashes posterior a la última transferencia.
