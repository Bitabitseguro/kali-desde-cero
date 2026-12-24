# Kali Linux desde cero, sin borrar Windows

Guía con imágenes para instalar Kali Linux en VirtualBox. **Ábrela aquí: https://bitabitseguro.github.io/kali-desde-cero/**

![Bit entre la casa de Windows y el taller de Kali](img/portada.jpg)

1. Instala [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. Descarga [Kali para VirtualBox](https://www.kali.org/get-kali/#kali-virtual-machines)
3. Extrae el archivo con [7-Zip](https://www.7-zip.org/)
4. En VirtualBox pulsa **Añadir** y elige el archivo `.vbox`
5. Pulsa **Iniciar**
6. Entra con usuario `kali` y contraseña `kali`
7. Cambia la contraseña con `passwd`
8. Guarda una instantánea en VirtualBox
9. Actualiza con `sudo apt update` y `sudo apt full-upgrade`
10. Haz tu primera revisión con `nmap localhost`

La página también explica el error VT-x, Kali sin internet y otras trabas.

Usa las herramientas solo en equipos tuyos o con permiso. No es un proyecto oficial de Kali ni de VirtualBox. Las pantallas son recreaciones. Hecho con ayuda de Claude, de Anthropic.

Canal: [Bit a Bit Seguro](https://www.youtube.com/@bitabitseguro)
