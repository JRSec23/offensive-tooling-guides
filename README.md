
<img width="1279" height="720" alt="image" src="https://github.com/user-attachments/assets/3b23dd29-7e4e-4d50-aa42-6fea495e22df" />

[![Platform](https://img.shields.io/badge/Platform-WSL2%20%7C%20Kali%20Linux-blue?style=flat-square)]()
[![GPU](https://img.shields.io/badge/GPU-RTX%205060%20(Blackwell%20sm__120)-76B900?style=flat-square)]()
[![CUDA](https://img.shields.io/badge/CUDA-12.8-76B900?style=flat-square)]()
[![Focus](https://img.shields.io/badge/Focus-Password%20Auditing%20%7C%20Red%20Team-red?style=flat-square)]()

Guía técnica para desplegar un entorno de auditoría de contraseñas con **Hashcat** acelerado por GPU (**NVIDIA GeForce RTX 5060**, arquitectura Blackwell `sm_120`) sobre **WSL2 con Kali Linux**, manteniendo aislamiento respecto al sistema host de Windows.

---

## Contexto y Problema

Integrar una GPU de última generación en un entorno de seguridad ofensiva no suele ser *plug-and-play*. Al intentar ejecutar un benchmark con Hashcat en una RTX 5060 (`sm_120`) utilizando el toolkit estándar de CUDA en los repositorios de Kali Linux (`12.4`), la compilación del kernel falla:

```text
nvrtcCompileProgram(): NVRTC_ERROR_INVALID_OPTION
nvrtc: error: invalid value for --gpu-architecture (-arch)
- Device #1: Kernel build failed.
```

**Causa raíz:** CUDA 12.4 no reconoce el identificador de arquitectura `sm_120`. El compilador NVRTC intenta generar código para una arquitectura ausente en su tabla de soporte.

### ¿Por qué WSL2 y no bare metal?

Ejecutar herramientas de auditoría directamente sobre el host de Windows aumenta innecesariamente la superficie de exposición. WSL2 permite ejecutar un entorno Linux completo con acceso directo a la GPU vía CUDA, manteniendo una separación operativa entre el laboratorio y el sistema principal.

---

## Diagnóstico Inicial

Verificaciones para confirmar que el problema reside en el toolkit dentro de WSL2 y no en el driver de Windows:

```bash
# Driver de NVIDIA (provisto por el host Windows)
nvidia-smi
# Salida observada: Driver 610.47 (compatible con Blackwell)

# Versión del toolkit de CUDA en WSL2
nvcc --version
# Salida observada: CUDA 12.4 (sin soporte para sm_120)

# Verificar presencia de NVRTC
find /usr -name "libnvrtc*" 2>/dev/null
# Salida observada: libnvrtc.so.12.4 (instalado pero desactualizado)
```

---

## Solución Paso a Paso

### 1. Compilar Hashcat desde la rama `master`

Los releases estables previos no incluían soporte completo para Blackwell. Se compila directamente desde el código fuente en `master`:

```bash
sudo apt update && sudo apt install -y git build-essential
git clone [https://github.com/hashcat/hashcat.git](https://github.com/hashcat/hashcat.git) hashcat-new
cd hashcat-new
make -j$(nproc)
```

> **Nota:** Las advertencias sobre plugins de Rust durante la compilación son normales y corresponden a módulos opcionales.

### 2. Instalar CUDA 12.8 manualmente

Los repositorios de NVIDIA para WSL-Ubuntu presentan incompatibilidad con Kali Linux debido a que el verificador de firmas GPG (`sqv`) rechaza SHA1 desde febrero de 2026. La alternativa es utilizar el instalador `.run` oficial:

```bash
wget [https://developer.download.nvidia.com/compute/cuda/12.8.0/local_installers/cuda_12.8.0_570.86.10_linux.run](https://developer.download.nvidia.com/compute/cuda/12.8.0/local_installers/cuda_12.8.0_570.86.10_linux.run)
sudo sh cuda_12.8.0_570.86.10_linux.run --toolkit --silent --override
```

> **Importante:** El flag `--toolkit` instala únicamente las herramientas de desarrollo. No instala drivers dentro de WSL2, ya que estos provienen del host Windows.

### 3. Resolver la dependencia de `libxml2`

El instalador de CUDA busca `libxml2.so.2`, pero Kali Linux incluye `libxml2.so.16`. Para resolverlo se crea un enlace simbólico:

```bash
# Confirmar la versión instalada
find /usr -name "libxml2.so*" 2>/dev/null
# Salida: /usr/lib/x86_64-linux-gnu/libxml2.so.16

# Crear symlink requerido por el instalador
sudo ln -s /usr/lib/x86_64-linux-gnu/libxml2.so.16 \
           /usr/lib/x86_64-linux-gnu/libxml2.so.2

# Ejecutar nuevamente el instalador
sudo sh cuda_12.8.0_570.86.10_linux.run --toolkit --silent --override
```

Actualizar el `PATH` y `LD_LIBRARY_PATH` para que el sistema utilice el nuevo toolkit:

```bash
echo 'export PATH=/usr/local/cuda-12.8/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

### 4. Recompilar Hashcat contra CUDA 12.8

Con CUDA 12.8 instalado, se recompila Hashcat para que enlace contra el compilador correcto:

```bash
cd ~/hashcat-new
make clean && make -j$(nproc)
```

---

## Resultado del Benchmark

```text
CUDA API (CUDA 13.3)
====================
- Device #1: NVIDIA GeForce RTX 5060, 7019/8150 MB, 30MCU

Hash-Mode 1000 (NTLM)
Speed.#1: 66,494.3 MH/s
```

Con **66.5 GH/s en NTLM**, un espacio de claves con patrón `Palabra+2dígitos` (frecuente en entornos corporativos) puede recorrerse en menos de un segundo, eliminando el tiempo de cracking como cuello de botella en auditorías de Active Directory.

---

## OPSEC y Aislamiento (Opcional Recomendado)

Para evitar que WSL2 monte automáticamente las unidades de Windows (como `C:\`) y mantener un aislamiento estricto del laboratorio, configura `/etc/wsl.conf` dentro de Kali Linux:

```ini
[automount]
enabled = false
```

Reinicia la instancia desde PowerShell en Windows con `wsl --shutdown` para aplicar el cambio.

---

## Autor

**Javier Ramírez (`JRSec23`)**  
Cybersecurity Administrator · Red & Blue Team Operations · Detection Engineering  
[GitHub](https://github.com/JRSec23)
