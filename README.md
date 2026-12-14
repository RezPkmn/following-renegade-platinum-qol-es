

# Following Renegade Platinum QoL (ES)

Edición en español de **Pokémon Following Renegade Platinum** con mejoras de calidad de vida, un Kit de Entrenador ampliado y tres tasas de shiny a elegir.

Combina la dificultad de Renegade Platinum (Drayano), el sistema de Pokémon acompañantes de Following Platinum (Mikelan98 y AdAstra) y el Renegade QoL (Ratchet83), adaptado al español y a Following.

> **Aquí no hay ROMs.** Solo se distribuyen parches `.xdelta`. Necesitas tu propia copia de Pokémon Platinum (USA), volcada de tu cartucho.

> **Hecho con ayuda de IA.** La parte técnica de lo nuevo (código, ensamblador, herramientas y parches) se hizo con ayuda de IA.

## Versiones

Las tres versiones son idénticas salvo la probabilidad de shiny.

| Parche | Tasa de shiny |
|---|---|
| `Following Renegade QoL ES (1 entre 100).xdelta` | 1/100 |
| `Following Renegade QoL ES (1 entre 500).xdelta` | 1/500 |
| `Following Renegade QoL ES (1 entre 4096).xdelta` | 1/4096 (la de 6.ª generación en adelante) |

## Instalación

Necesitas:
- **Pokémon Platinum (USA)**, versión **Rev 0** (número de serie 3541), volcado de tu propio cartucho;
- **Delta Patcher** o cualquier programa para aplicar parches xdelta.

Pasos:
1. Abre Delta Patcher.
2. En "Original file" elige tu ROM de Pokémon Platinum (USA).
3. En "XDelta patch" elige el parche de la versión que quieras.
4. Pulsa "Apply patch".

El parche se aplica sobre el **Platino original, no sobre una ROM de Renegade**: ya lleva Renegade y Following dentro.

### Comprobar la ROM

ROM base esperada (Pokémon Platinum USA Rev 0):
- SHA-1 `ce81046eda7d232513069519cb2085349896dec7`

Si Delta Patcher da un error de checksum, tu ROM base es otra (por ejemplo, la Rev 1 o una ROM ya parcheada).

ROM resultante de cada versión:

| Versión | SHA-1 |
|---|---|
| 1 entre 100 | `b52308d1a4ab8bcf8500a2ab42c5b860c509c837` |
| 1 entre 500 | `7959168406e0fb7a6217258b9be799337bc57ebf` |
| 1 entre 4096 | `2c3efc60173f50c7669d32414c5887f842906ec6` |

## Novedades de esta edición

### Tasa de shiny

Tres versiones: 1/100, 1/500 y 1/4096. El cálculo es el del juego original; solo cambia el umbral. Los shiny siguen saliendo de forma natural, a partir del PID, como en cualquier partida.

### Naturalezas con sus estadísticas

En la ficha del Pokémon, la naturaleza muestra qué estadística sube y cuál baja, por ejemplo **Firme (+At -AtEsp)**. Las naturalezas neutras indican **(neutra)**.

### Kit de Entrenador

Se usa desde la Mochila o registrándolo en el botón **Y**. Funciona en cualquier sitio.

Menú principal:

| Opción | Qué hace |
|---|---|
| **PC** | Abre un submenú con el PC y otras opciones (ver abajo). |
| **Vuelo** | Abre el mapa de Vuelo. Sigue las reglas de la MO: hace falta la Medalla Adoquín y estar en el exterior, pero ningún Pokémon necesita saber Vuelo. |
| **Recordar mov.** | Eliges un Pokémon y le enseñas un movimiento que ya podía aprender. |
| **Olvidar mov.** | Eliges un Pokémon y un movimiento, y lo olvida (pide confirmación). |
| **Exp. al límite** | Deja la experiencia del Pokémon a 1 punto de subir de nivel. No hace nada si el Pokémon ya está al nivel 100. |

Submenú **PC**:

| Opción | Qué hace |
|---|---|
| **Sacar Pokémon** | PC en modo sacar. |
| **Dejar Pokémon** | PC en modo dejar. |
| **Mover Pokémon** | PC en modo mover. |
| **Mover objetos** | PC en modo mover objetos. |
| **Curar equipo** | Cura al equipo por completo, como en un Centro Pokémon. |
| **Cambiar habilidad** | Ver más abajo. |
| **Estado alterado** | Pone a un Pokémon envenenado, quemado, paralizado o dormido. Útil para Agallas, Velo Pastel, Fachada, etc. |

#### Cambiar habilidad

- Alterna entre la **habilidad 1 y la habilidad 2** de la especie. Si la especie solo tiene una, el Kit te avisa.
- **No toca el PID**, así que no cambian la naturaleza, el sexo ni si es shiny.
- **Al evolucionar, el juego recalcula la habilidad** a partir del PID y puede volver a la anterior. Si pasa, cámbiala otra vez con el Kit.
- **Legalidad:** un Pokémon con la habilidad cambiada ya no coincide con su PID, y PKHeX lo marcará como ilegal si lo quieres pasar a Pokémon HOME. Ten en cuenta que muchos Pokémon de Renegade ya tienen habilidades distintas a las oficiales.

### Mejoras de Renegade QoL (adaptadas al español y a Following)

| Función | Detalles |
|---|---|
| **Límite de nivel** | Tus Pokémon no pueden pasar del nivel del Pokémon más fuerte del siguiente líder. Al llegar al límite dejan de ganar experiencia y los Caramelos Raros no tienen efecto. El límite sube con cada medalla y desaparece al ser Campeón. |
| **Caramelos Raros infinitos** | Un científico en el Centro Pokémon de Pueblo Arena te da 99 Caramelos Raros cada vez que hablas con él. También te da el Kit de Entrenador. |
| **Repelente infinito** | Al usar cualquier Repelente se activa sin gastarse y no se acaba nunca. Úsalo otra vez para desactivarlo. |
| **Objetos a 1 $** | Todo cuesta 1 $ en las tiendas. Los objetos pensados para vender (Pepita, Perlas, Polvoestelar, Hueso Raro…) mantienen su precio de venta. |

Límites de nivel:

| Medallas | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | Campeón |
|---|---|---|---|---|---|---|---|---|---|---|
| Nivel máximo | 16 | 26 | 33 | 39 | 44 | 53 | 56 | 62 | 78 | 100 |

Como un Pokémon de nivel 100 en la 4.ª generación, un Pokémon en el límite no gana EV en combate. Las vitaminas y las bayas que bajan EV siguen funcionando.

**Diferencia con el Renegade QoL original:** aquí la probabilidad de captura es la normal de Renegade. El original captura siempre al 100 %.

### Correcciones

- **Vuelo del Kit de Entrenador (corregido en v1.1):** en la v1.0, el Vuelo del Kit te dejaba en un punto cualquiera de la ciudad, a veces dentro de un árbol o de un edificio, sin poder moverte. Ahora aterrizas en el mismo sitio que con la MO Vuelo, delante del Centro Pokémon. Este fallo venía del Renegade QoL original.
- **Cuelgue al hacer soft reset (fallo de Following Platinum):** al hacer soft reset (L+R+START+SELECT), el juego podía quedarse congelado en la intro o en la pantalla de título, con la música sonando y sin responder a los botones. Está corregido y el soft reset funciona con normalidad, también para hacer reset en busca de shiny.

### Créditos en el juego

El texto del Profesor al empezar partida y la información del PC de la casa del jugador incluyen los créditos de esta edición.

## Historial de versiones

- **v1.1:** corregido el punto de aterrizaje del Vuelo del Kit de Entrenador.
- **v1.0:** primera versión pública.

## Notas

- **Las partidas existentes funcionan.** Si vienes de una versión anterior de este parche, tu partida sirve tal cual.
- **No mezcles parches.** Aplica el parche sobre una ROM de Platino limpia.
- Si tu partida está guardada dentro del Centro Pokémon de Pueblo Arena, sal y vuelve a entrar para que aparezca el científico.

## Documentación de Renegade Platinum

En la carpeta [`Documentación`](Documentación) está la documentación de Renegade Platinum v1.3.0: Pokémon salvajes, equipos de los entrenadores, cambios de Pokémon, movimientos, tipos, objetos, evoluciones, intercambios y eventos especiales. Este parche no cambia nada de eso, así que sigue siendo válida. Los datos que sí cambian en esta edición (tasa de shiny y Kit de Entrenador) ya están corregidos en esos documentos.

Documentación oficial de Renegade Platinum: https://pastebin.com/u/RenegadePlatinum

## Créditos

| Autor | Aportación |
|---|---|
| **Drayano** | Renegade Platinum |
| **Mikelan98 y AdAstra** | Following Platinum |
| **chensquared-art** | Integración de Following y Renegade |
| **Drakyem** | Traducción al español de Renegade Platinum |
| **christt105** | Traducción de Following Platinum y de la versión combinada |
| **Ratchet83** | Renegade QoL |
| **Rez (@Rez_PKMN)** | Esta edición: tasas de shiny, naturalezas, Kit de Entrenador ampliado, adaptación del QoL al español y a Following, y corrección del soft reset |

Pokémon es propiedad de Nintendo, Creatures Inc. y GAME FREAK inc. Este es un proyecto de fans sin ánimo de lucro.
