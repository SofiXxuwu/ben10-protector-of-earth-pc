# Plan de investigación: port de Ben 10: Protector of Earth a PS3

**Rama:** `ps3-port`  
**Estado:** planificación; todavía no existe una compilación para PS3.

## 1. Objetivo

Investigar la adaptación del proyecto de recompilación estática de *Ben 10: Protector of Earth* para crear una aplicación homebrew nativa de PS3 con HEN. El objetivo es no ejecutar la versión de Windows ni depender de un emulador de PS2. El runtime seguirá necesitando reproducir los servicios de PS2 que use el juego.

## 2. Punto de partida

Según los archivos del repositorio inspeccionados:

- `tools/build.ps1` configura PS2Recomp con MSVC y Ninja en Windows.
- `patches/README.md` indica que PS2Recomp y paraLLEl-GS se obtienen aparte y reciben parches.
- El backend gráfico documentado utiliza paraLLEl-GS y Vulkan.
- `overrides/ben10_videos.cpp` utiliza FFmpeg para decodificar vídeos Bink.
- Los overrides dependen de clases y servicios del runtime PS2Recomp.
- El repositorio no incluye los archivos del juego.

Por tanto, el proyecto actual no es todavía un proyecto PS3 ni contiene una ruta de compilación para esa consola.

## 3. Arquitectura objetivo por investigar

1. **Código recompilado:** comprobar compatibilidad del C++ generado con el compilador y ABI de PS3.
2. **Runtime PS2:** auditar memoria, interrupciones, temporización, IOP, SPU2, GS, CD/DVD y controles.
3. **Gráficos:** investigar un backend compatible con RSX y las interfaces homebrew disponibles; reemplazar la ruta Vulkan/paraLLEl-GS si no es viable.
4. **Audio y vídeo:** evaluar adaptación de audio y FFmpeg, memoria y rendimiento.
5. **Entrada y almacenamiento:** adaptar controles, lectura de datos, configuración y partidas guardadas.
6. **Sistema y empaquetado:** generar ejecutable y paquete homebrew válido para instalación mediante HEN.

Esta arquitectura es una hipótesis de trabajo, no una implementación existente.

## 4. Herramientas y entorno

Investigar antes de compilar:

- **PSL1GHT / ps3toolchain:** opciones de toolchain homebrew para PS3.
- **APIs y ejemplos homebrew:** vídeo, RSX, audio, controles, archivos y memoria; comprobar licencias y compatibilidad.
- **PPU y SPU:** identificar qué partes del runtime usan cada procesador.
- **CMake y dependencias:** verificar compiladores, bibliotecas y opciones requeridas.
- **Compilación externa:** evaluar CI o una máquina Linux remota, ya que el usuario solo dispone de Android y PS3. No subir ISOs ni archivos del juego a servicios externos.

HEN permite ejecutar homebrew compatible; no compila el proyecto ni sustituye al toolchain.

## 5. Fases

### Fase A — Auditoría (actual)

- [ ] Leer README y documentación de compilación.
- [ ] Inventariar dependencias, submódulos y parches.
- [ ] Localizar llamadas a Vulkan, Win32/MSVC y APIs del sistema anfitrión.
- [ ] Separar código recompilado de runtime.
- [ ] Confirmar licencias y condiciones de redistribución.

**Salida:** mapa de componentes clasificados como reutilizables, adaptables, reemplazables o pendientes.

### Fase B — Prueba mínima del toolchain

- [ ] Elegir una versión verificable del toolchain.
- [ ] Compilar una aplicación de prueba independiente.
- [ ] Empaquetarla e instalarla en PS3 con HEN.
- [ ] Registrar firmware, resultados y errores.

**Salida:** aplicación mínima ejecutándose en hardware real; esto no prueba compatibilidad con el juego.

### Fase C — Portabilidad del runtime

- [ ] Crear una capa de plataforma PS3 separada.
- [ ] Sustituir dependencias específicas de Windows.
- [ ] Diseñar y probar backend gráfico RSX.
- [ ] Adaptar audio, temporización, entrada, almacenamiento y lectura de datos.
- [ ] Medir memoria y rendimiento.

### Fase D — Integración del juego

- [ ] Generar código recompilado desde una copia legítima del disco del usuario.
- [ ] Compilar e integrar overrides.
- [ ] Resolver errores de ABI, enlace, memoria y comportamiento.
- [ ] Probar arranque, menús, niveles, audio, vídeos y guardado.

### Fase E — Empaquetado y pruebas

- [ ] Generar paquete homebrew instalable.
- [ ] Probar instalación, arranque, controles, guardado y cierre en PS3 Super Slim con HEN.
- [ ] Documentar errores, rendimiento y limitaciones.
- [ ] No distribuir archivos del juego ni material protegido sin autorización.

## 6. Restricciones actuales

- El usuario tiene PS3 Super Slim con HEN y teléfono Android; no dispone de PC propio.
- Android puede servir para revisar GitHub y editar archivos, pero no se debe asumir que puede compilar el proyecto completo.
- Probablemente hará falta CI o Linux remoto con toolchain PS3; hay que comprobarlo antes de depender de ello.
- No instalar PKG experimentales sin verificar origen y contenido.
- No modificar ni eliminar archivos originales durante la auditoría.

## 7. Próximos pasos

1. Completar inventario del árbol y dependencias externas.
2. Leer `README.md`, `docs/ANALISE.md`, `docs/CHECKLIST.md` y `patches/README.md`.
3. Examinar CMake y localizar dependencias de Vulkan y del sistema operativo.
4. Preparar una tabla de portabilidad antes de escribir código PS3.

## 8. Definición de éxito

Solo se considerará un port nativo de PS3 cuando una compilación homebrew creada para la arquitectura y APIs de PS3 arranque y permita jugar de forma verificable en hardware real. Una rama, un plan, una compilación de PC o un PKG no probado no cuentan como port terminado.
