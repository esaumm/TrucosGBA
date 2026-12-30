# Trucos GBA 5.4.1 para Nintendo DSi

**Creado por esaumm**

Elige un juego de Game Boy Advance, marca los trucos que quieras usar y arráncalo desde TWiLight Menu++. Trucos GBA identifica la edición del juego, prepara los archivos en la tarjeta SD y abre GBARunner3.

**Para empezar, busca `TrucosGBA.nds` y comprueba que la pantalla indique 5.4.1.** Si tienes el proyecto completo, el archivo correcto está en `https://github.com/esaumm/TrucosGBA/releases/tag/v5.4.1`. El ejecutable de la raíz del proyecto pertenece a una versión anterior.

> **Antes de probar trucos**, guarda en el ordenador una copia de tus archivos `.sav` y, si ya existe, de la carpeta `TrucosGBA`. Si esperabas continuar una partida y el programa propone empezar de cero, pulsa **B** y revisa el apartado de guardados.

## 1. Instalación

Necesitas una Nintendo DSi o DSi XL con TWiLight Menu++ funcionando en modo DSi desde la tarjeta SD, tus propios juegos `.gba` descomprimidos y GBARunner3. Comprueba primero que el juego arranca desde tu selector habitual.

Para los trucos de memoria, esta versión requiere **GBARunner3 con CRC32 `1572CAAB` y tamaño de 220.096 bytes**. El CRC32 identifica la compilación del motor. En Windows puedes comprobarlo con la opción CRC-32 de 7-Zip, si lo tienes instalado. Cambiar el nombre de otro ejecutable no lo hace compatible.

1. Apaga la consola e introduce la SD en el ordenador.
2. Copia únicamente `TrucosGBA.nds` de la versión 5.4.1 a la raíz de la tarjeta o a una carpeta de aplicaciones. El catálogo, los idiomas y la fuente japonesa van integrados.
3. Conserva tu instalación de GBARunner3 y su carpeta `_gba`. El selector busca `GBARunner3.nds` en la raíz, en `/_gba/` y en `/_nds/`, en ese orden. Si hay varias copias, comprueba la primera.
4. Deja espacio libre para una copia de cada juego que uses con trucos, sus partidas, los respaldos y las variantes del motor.
5. Expulsa la tarjeta de forma segura, vuelve a colocarla en la consola y abre `TrucosGBA.nds` desde TWiLight Menu++.

Ejemplo de una tarjeta ya preparada

```
SD/
├── TrucosGBA.nds
├── GBARunner3.nds
├── _gba/
├── _nds/
└── roms/
    └── gba/
        ├── Golden Sun.gba
        └── Golden Sun.sav
```

Puedes mantener otra organización para tus juegos. El programa crea `/TrucosGBA/` automáticamente. Al actualizar, conserva esa carpeta y los archivos originales. No hace falta copiar archivos `.bak`, catálogos externos ni herramientas de desarrollo para instalar la aplicación.

## 2. Primera partida con trucos

1. En la biblioteca, usa la cruceta y **A** para entrar en una carpeta y elegir el `.gba` original.
2. Comprueba en la pantalla superior el nombre del perfil, el Game Code y el CRC32. Para la primera prueba, elige un juego con coincidencia exacta.
3. Abre una categoría con **A** y marca un solo truco. La carpeta **Activos** reúne tus selecciones. Si había opciones de una sesión anterior, **X** las desmarca todas.
4. Pulsa **START**. Lee el aviso de guardado y elige qué progreso quieres continuar. Espera sin retirar la SD.
5. Si has elegido un truco de memoria, carga la partida y pulsa **L + R + A** a la vez. Comprueba el efecto en el juego. Pulsa **L + R + B** para detenerlo.
6. Si el resultado es el esperado y quieres conservarlo, guarda desde el propio juego y espera a que termine. Preparar una copia no guarda el avance de la partida.

### Dos formas de aplicar los trucos

| Tipo | Cuándo se activa | Cómo se desactiva |
|---|---|---|
| Memoria o RAM | Empieza apagado. Pulsa **L + R + A** durante la partida. | **L + R + B** detiene las escrituras del grupo. |
| Cambio al arrancar | Se aplica a la copia del juego antes de abrirla. | Vuelve al selector, desmarca la opción y arranca de nuevo. |

**Desactivar no deshace lo conseguido.** Por ejemplo, al apagar el dinero infinito dejará de reponerse, pero el saldo puede permanecer. Si ya guardaste ese progreso, necesitarás una partida anterior para recuperarlo. Algunos juegos guardan automáticamente.

Los botones activan o desactivan **juntos** todos los trucos de RAM marcados. No aparece un menú dentro del juego. Para cambiar un truco individual o elegir otra especie de Pokémon, vuelve al selector. Si combinas ambos tipos, los botones solo controlan la parte de RAM.

## 3. Controles

### Biblioteca de juegos

| Botón | Función |
|---|---|
| Arriba / abajo | Mover el cursor. |
| Izquierda / derecha | Cambiar de página. |
| **A** / **B** | Abrir una carpeta o juego / volver a la carpeta anterior. |
| **L** / **R** | Idioma anterior / siguiente. |
| **X** | Generar un informe de la carpeta actual y sus subcarpetas. |
| **Y** | Abrir el menú de energía. **A** reinicia, **X** apaga y **B** cancela. |
| **SELECT** | Salir del selector. |

El orden de idiomas es **Español → English → Italiano → Deutsch → 日本語**. Después del último se vuelve al primero. La aplicación arranca en español. Cambiar de idioma traduce la interfaz y los avisos. Los títulos, las descripciones individuales de los trucos y el informe conservan su idioma de origen. La región del juego se detecta por separado.

### Pantalla de trucos

| Botón | Función |
|---|---|
| **A** | Abrir una categoría o marcar y desmarcar una opción. |
| **B** | Retroceder un nivel. |
| **X** | Desmarcar todo. Para jugar sin trucos, pulsa después **START**. |
| **START** | Guardar la selección e iniciar desde cualquier carpeta. |
| **SELECT** | Abrir el catálogo manual. |
| **L** | Avanzar 100 posiciones cuando la lista lo permita. |
| **R** | Cambiar de motor o de modo de arranque. Comprueba el indicador superior. |
| **Y** | Según el aviso en pantalla, mostrar otra región, recuperar la detección automática o preparar sin iniciar. |
| **L + Y** | Con algún truco marcado, preparar la copia sin abrir el juego. |

Las listas largas se dividen en bloques de 26 opciones y páginas de 13. Si dos trucos escriben en la misma posición, el último puede sustituir al anterior. Revisa **Activos** antes de empezar. Aunque no aparezca un conflicto, dos efectos pueden interferir dentro del juego.

El límite es de **11 líneas de código de RAM simultáneas**. Un solo truco puede ocupar varias. Si alcanzas el límite, desmarca alguno. Las opciones especiales de Pokémon que se aplican al arrancar tienen sus propios límites.

## 4. Cómo se elige el perfil

Un perfil es la lista de trucos asociada a una edición concreta. El catálogo incluye **125.356 opciones en 1.427 versiones**. Cuenta por separado variantes de objetos, personajes, cantidades y posiciones. Hay ediciones europeas, estadounidenses y japonesas, entre otras. La cobertura y el funcionamiento de cada código pueden variar.

1. **CRC32 exacto.** Coincide la huella del archivo completo. Es la opción preferente, aunque algún truco puede fallar.
2. **Game Code.** Si no coincide la huella, se buscan los cuatro caracteres de la cabecera. Dos revisiones pueden compartir código y utilizar distintas posiciones de memoria.
3. **Otra región.** Cuando existe una sugerencia, el programa puede ofrecerla si falta un perfil local o mediante **Y**. Revisa el nombre del perfil antes de aceptar.
4. **Selección manual.** Pulsa **SELECT** en la pantalla de trucos. Usa **L/R** para saltar por inicial, izquierda/derecha para cambiar de página y **A** para elegir. **B** cancela y **X** recupera la detección automática.

Cambiar de perfil no cambia el archivo del juego. Las opciones de diferentes perfiles se consultan por separado. Si elegiste uno manual, vuelve a seleccionarlo para recuperar sus marcas. Las opciones que requieren una ROM exacta pueden ocultarse en otro perfil.

**Beta** indica que el efecto aún requiere comprobación. En **Adaptados (beta)** se usan posiciones estimadas a partir de otras versiones. Ante una advertencia, prueba una sola opción con una copia de la partida. Si el juego se bloquea, muestra datos extraños o cambia algo inesperado, evita guardar.

## 5. Partidas, copias y recuperación

### Dónde se busca la partida original

Para `roms/gba/Juego.gba`, el selector comprueba estas ubicaciones.

```
SD/roms/gba/Juego.sav
SD/roms/gba/saves/Juego.sav
SD/saves/Juego.sav
SD/roms/gba/Juego.gba.sav
```

Si encuentra varios guardados diferentes, se detiene para que puedas revisarlos. Haz una copia de todos en el ordenador antes de reorganizarlos. Para jugar sin trucos con el original, es preferible tener `Juego.sav` junto a `Juego.gba`.

### Qué opción elegir

| Situación | Qué hacer |
|---|---|
| Es tu primera vez con trucos y hay un guardado original | El programa copia y verifica esa partida para continuar en `/TrucosGBA/`. |
| Aparecen dos progresos y quieres seguir donde lo dejaste con trucos | Pulsa **A · Seguir en TrucosGBA**. |
| Quieres descartar el avance de la copia y volver a partir del original | Con trucos elegidos, pulsa **X · Reimportar original** y lee la segunda confirmación. Se sustituye la copia activa. |
| Quieres continuar el avance de TrucosGBA sin trucos | Desmarca todo con **X**, pulsa **START** y elige **A** si te pregunta. |
| Quieres jugar con la partida normal | Desmarca todo, pulsa **START** y elige **X · Usar original** si aparece. El juego podrá guardar en el archivo normal. |
| Te ofrece una partida nueva cuando esperabas otra | Pulsa **B**. Comprueba el nombre, la ruta y la extensión del `.sav` antes de continuar. |

Con trucos, el selector mantiene la ROM limpia y el guardado original separados de la copia activa. **El progreso de la copia no se sincroniza automáticamente con el original.** El selector reutiliza la misma ruta de guardado para el mismo archivo y ubicación. Mover, renombrar o modificar el `.gba` puede hacer que aparezca otro progreso.

### Qué hay en `/TrucosGBA/`

- **`.gba` y `.sav`** — copia de trabajo y su partida. La ROM se reutiliza o se vuelve a preparar cuando cambia la selección.
- **`.sav.XXXXXXXX.bak`** — respaldos identificados por la huella del contenido. Pueden existir varios. El nombre no indica cuál es el más reciente.
- **`Motor-XXXXXXXX.nds`** — motores preparados para distintas combinaciones. No los abras directamente.
- **`.sel`** — opciones marcadas. No contienen el progreso del juego.
- **`.json` y `.argv`** — configuraciones y accesos especiales de arranque.
- **`Informe-001.txt` y siguientes** — informes de la biblioteca.

### Recuperar un respaldo sin sustituir el original

1. Apaga la consola y copia al ordenador la carpeta `TrucosGBA` y los guardados originales.
2. Localiza el `.bak` correspondiente a tu juego. La pantalla de confirmación muestra el nombre de la partida activa. Busca ese mismo prefijo en los respaldos.
3. En una carpeta de prueba, coloca una copia limpia del juego y una **copia** del respaldo. Usa un nombre nuevo para ambos, por ejemplo `Prueba.gba` y `Prueba.sav`. Comprueba que no quede la extensión `.bak` al final.
4. Abre esa copia sin trucos y comprueba el progreso. Conserva los demás archivos hasta encontrar el guardado correcto.

## 6. Ejemplos y casos conocidos

### Golden Sun en español

En `AGSS` con CRC32 `C63008D6` hay 233 opciones. Para una primera prueba, selecciona **Dinero → Dinero infinito (beta)**, inicia el juego y pulsa **L + R + A** cuando controles al personaje. Comprueba el saldo. Para detener la reposición, pulsa **L + R + B**.

También hay carpetas por personaje y combinaciones de PS y PP. En **Hierbas por hueco**, la recarga depende de que quede una hierba normal en la posición elegida. En *La Edad Perdida* española, el perfil de otra región sigue sin estar verificado.

### Pokémon Esmeralda y Rubí en español

Las siguientes opciones corresponden a Esmeralda `BPES / 8C4D3108` y Rubí `AXVS / 429D5C3D`. Se aplican al arrancar.

- **Pokémon salvajes** — selecciona una especie por número. Los cambios afectan a encuentros terrestres, como hierba y cuevas.
- **Mochila → x99 - Master Ball** — marca hasta ocho tipos de objeto. Habla con el dependiente de la tienda de Pueblo Escaso, cierra el diálogo y revisa la mochila. No hace falta comprar. Si falta espacio, libera un hueco.
- **Tienda** — cambia el primer producto a la venta. Si te ofrecen una Master Ball de una en una, comprueba que elegiste **Mochila**.
- **Dinero** — recibir 999.999 al hablar con el dependiente y evitar que el dinero disminuya son opciones distintas. Para comprar puede seguir siendo necesario tener saldo suficiente.
- **Bolas y medicinas infinitas** — también puede afectar a la venta y al descarte de objetos.

En Esmeralda, conserva el arranque JIT predeterminado si te funciona. **R** permite probar el modo original. Para preparar una prueba sin códigos de RAM, mantén **L** y pulsa **Y**. Si aparece el aviso correspondiente, abre `Esmeralda-XXXXXXXX.argv` en la carpeta `TrucosGBA` desde TWiLight Menu++.

### Dragon Ball Advanced Adventure

En la edición europea `BDVP / 6C135820`, **Infinite HP (1)** puede impedir que el rival pierda vida en combate 1 contra 1. Si ocurre, desmarca el truco y vuelve a iniciar. La versión 5.4.1 conserva el perfil original de 11 opciones.

## 7. Informe de compatibilidad

Entra en la carpeta de tus juegos y pulsa **X** en la biblioteca. El análisis incluye hasta 12 niveles de subcarpetas y omite carpetas ocultas, `TrucosGBA`, `_nds` y `_gba`. Puede tardar varios minutos. Mantén **B** para detenerlo al terminar el archivo actual. Espera al mensaje final.

Abre `/TrucosGBA/Informe-001.txt` o el siguiente número disponible. Cada fila contiene el tipo de coincidencia, el Game Code, el CRC32, el número de opciones y el nombre del archivo.

| Marca | Significado |
|---|---|
| CRC | Perfil con la misma huella. |
| CODIGO | Coincidencia por Game Code. |
| REGION | Sugerencia de otra región. |
| TXT | Opciones de un archivo personal sin perfil de catálogo. |
| FALTA | No se encontraron opciones. |
| ERROR | No se pudo leer o validar el archivo. |

Para comunicar un fallo basta con compartir la fila afectada, la versión del programa, el modelo de consola, el nombre del truco, el modo de juego y lo que ocurrió con y sin él. Revisa los nombres de archivo antes de compartir el informe. No hace falta enviar la ROM ni la partida.

## 8. Añadir códigos propios

Esta opción es avanzada. Usa un archivo `.txt` llamado como el CRC32 de **tu ROM**, con ocho caracteres hexadecimales en mayúsculas. Por ejemplo, para Golden Sun español `C63008D6`, crea `/TrucosGBA/C63008D6.txt`. El siguiente ejemplo reproduce la opción de 50.000 monedas incluida para esa edición.

```
[50000 monedas]
82000250 C350
82000252 0000
```

Guarda el archivo como texto ASCII sin BOM. Usa un título entre corchetes, una línea por código y un solo espacio entre los ocho y los cuatro dígitos. Puedes añadir comentarios en líneas que empiecen por `#`.

Se admiten hasta 48 grupos de 11 líneas cada uno. El límite activo sigue siendo de 11 líneas en total. Usa CodeBreaker sin cifrar de tipos 2, 3, 6 y 8 en RAM. El tipo 7 solo se admite como primera línea de un par. No incluyas códigos maestros. Si hay un error de formato, el selector descarta el archivo completo y conserva el catálogo integrado.

## 9. Solución de problemas

| Problema | Qué comprobar |
|---|---|
| El selector no muestra el juego | Descomprime el `.gba` y sácalo de `/TrucosGBA/`. La biblioteca muestra hasta 2.048 entradas por carpeta. |
| Falta GBARunner o el motor no admite trucos | Revisa la ruta y el CRC32 de GBARunner3. GBARunner2 no ejecuta los códigos de RAM del selector. |
| El juego se queda en blanco | Prueba el original desde tu selector habitual. Después usa **X** y **START** en Trucos GBA sin trucos. Añade solo uno y comprueba el perfil. |
| Un truco no responde | Comprueba si es de RAM o de arranque, la revisión del juego y el momento de activación. En RAM, pulsa los tres botones a la vez tras cargar la partida. |
| Aparece un error de copia o un archivo temporal | Apaga la consola cuando termine la actividad de la SD. Respalda los archivos en el ordenador y revisa el espacio libre. No borres la carpeta completa. |
| POWER tarda en responder | En la biblioteca, prueba **Y** y elige reiniciar o apagar. Dentro del juego, GBARunner3 gestiona POWER y puede tardar. No fuerces el apagado mientras se guarda. |

## Créditos y alcance

Trucos GBA usa BlocksDS, el cargador ARM7 de devkitPro hbmenu y una adaptación del núcleo ARM7 de BlocksDS. El motor GBARunner3 de Gericom se toma de la instalación del usuario. La interfaz japonesa utiliza Misaki Gothic de Num Kadoma.

El catálogo combina aportaciones de GBA Cheat Patcher Studio, GameHacking.org, MiSTer, Libretro y metadatos de No-Intro. Las opciones de Pokémon se apoyan en datos de los proyectos pret y en códigos específicos de cada edición. El proyecto conserva los avisos de licencia y atribución en sus archivos fuente.

Se han probado funciones del selector, la escritura en memoria y el arranque de una selección de juegos. Una coincidencia de CRC32 identifica la edición. No garantiza que todos los trucos funcionen en cada modo de juego o consola.
