<p align="center">
  <img src="docs/prune.svg" width="96" alt="P-Rune" />
</p>

<h1 align="center">P-Rune</h1>

<p align="center">
  Debloater y ajustes para <b>Windows 11</b>, con vista previa de cada cambio y deshacer exacto.<br />
  En 9 idiomas.
</p>

<p align="center">
  <b>Página y descarga:</b> <a href="https://prune.lbuccella.com">prune.lbuccella.com</a>
</p>

![Inicio](docs/screenshots/inicio.png)

> [!WARNING]
> P-Rune modifica el registro de Windows, quita apps preinstaladas e instala programas, y corre como
> administrador. Revisá el plan antes de aplicar cada cambio. Se distribuye **sin garantía**: usalo bajo
> tu responsabilidad. Quitar apps no se puede deshacer desde P-Rune; se reinstalan desde Microsoft Store.

## Qué hay en este repositorio

Las versiones publicadas de P-Rune y sus notas. Los instaladores de cada versión están en
[Releases](../../releases).

El código fuente no se publica acá.

## Instalación

Descargá el instalador **`.msi`** desde [la página](https://prune.lbuccella.com) o desde
[Releases](../../releases/latest) (también hay uno `.exe` hecho con NSIS; es el mismo programa). Se
instala para todo el equipo en `Program Files\P-Rune` y pide permisos de administrador al abrirse.

Los ejecutables todavía no están firmados con un certificado de código: Windows SmartScreen puede
mostrar "editor desconocido". Las actualizaciones automáticas sí van firmadas con la clave del proyecto.

Requiere Windows 11 de 64 bits.

## Comprobar una descarga

Cada versión muestra la huella SHA-256 de sus instaladores, en Releases y debajo del botón de descarga
de la página. Para compararla con el archivo que bajaste, en PowerShell:

```powershell
Get-FileHash .\P-Rune_x.y.z_x64_es-ES.msi -Algorithm SHA256
```

Si la huella no coincide, no lo instales.

## Qué hace

- **Tweaks** de privacidad, IA/Copilot, Inicio, búsqueda, barra de tareas, Explorador, apariencia,
  gaming, servicios y plan de energía. Cada switch muestra el estado **real** del registro.
- **Plan antes de aplicar**: el diff exacto de cada valor que se va a escribir.
- **Historial con deshacer**: guarda el valor anterior exacto; si algo cambió después, avisa antes de pisarlo.
- **Perfiles** (Privacidad, Escritorio limpio, Gaming, Equipo liviano) que marcan varios tweaks de una.
- **Exportar e importar la configuración** para llevarla a otra PC; al importar se muestra qué cambiaría.
- **Punto de restauración** antes de cambios grandes o de quitar apps.
- **Cambios que Windows deshizo**: si una actualización vuelve atrás un tweak o reinstala una app que
  quitaste, P-Rune avisa y deja reaplicarlo o ignorarlo.
- **Servicios**: desactiva servicios de Windows descartables, cada uno marcado por riesgo.
- **Inicio de Windows**: lo que arranca al iniciar sesión, con su firmante. Se desactiva como lo hace el
  Administrador de tareas, sin borrar nada.
- **Windows Update**: pausar hasta 5 semanas, horas activas y no instalar drivers por Windows Update.
- **Red**: DNS de cada conexión (IPv4 e IPv6) con DNS cifrado, y el proxy. Cada cambio de DNS vuelve
  atrás solo si no se confirma.
- **Bloatware**: quita apps Appx de una lista curada; lo esencial (Store, winget, Terminal,
  Calculadora, Seguridad de Windows) nunca aparece.
- **Programas**: instala y actualiza ~40 programas confiables con winget, con una revisión previa que
  muestra el **SHA-256 del instalador** para verificarlo en VirusTotal.
- **Disco**: encuentra las carpetas que más ocupan y **limpia lo descartable** con vista previa.
- **Dispositivos** (experimental, dentro de Disco): cada disco físico con su modelo, temperatura, horas de
  uso, estado de salud, vida útil restante en los SSD y el detalle SMART o NVMe. Solo lee: nunca le escribe
  nada a un disco.
- **Reparación**: revisa si Windows tiene archivos del sistema dañados y, si hace falta, los repara con
  las herramientas del propio Windows (SFC y DISM). Analizar no modifica nada; reparar pide confirmación,
  crea antes un punto de restauración y nunca reinicia la PC.
- **Temas**: Moderno (oscuro) y Aero 7, con transparencia real opcional.
- **Tamaño de la interfaz**: automático según la pantalla, o 100 %, 110 %, 125 % y 150 % desde
  Preferencias.
- **Idiomas**: español, English, Português (Brasil), Français, Deutsch, Italiano, 简体中文, 日本語 y Русский.
- **Actualizaciones**: P-Rune avisa cuando hay una versión nueva y se actualiza sola, verificando la
  firma del instalador y confirmando con Windows que sos vos antes de instalar.

| Tweaks | Plan de cambios |
|---|---|
| ![Tweaks](docs/screenshots/tweaks.png) | ![Plan](docs/screenshots/plan.png) |

| Dispositivos | Revisión antes de instalar |
|---|---|
| ![Dispositivos](docs/screenshots/dispositivos.png) | ![Instalación](docs/screenshots/instalacion.png) |

| Reparación | WMO |
|---|---|
| ![Reparación](docs/screenshots/reparacion.png) | ![WMO](docs/screenshots/wmo.png) |

| Disco | Tema Aero 7 |
|---|---|
| ![Disco](docs/screenshots/disco.png) | ![Aero](docs/screenshots/aero.png) |

## Seguridad

- **Sin PowerShell ni consola**: el registro, las apps y la energía se manejan con las API de Windows.
- **winget verificado**: se ejecuta solo si la firma es de Microsoft.
- **Historial protegido**: solo los administradores pueden escribirlo, y cada entrada se valida antes de deshacer.
- **Actualizaciones firmadas**: solo se instalan si están firmadas con la clave del proyecto y la firma
  cubre la versión anunciada.
- **Limpieza a prueba de enlaces**: nunca entra en uniones ni enlaces simbólicos.

Para reportar una vulnerabilidad, ver [SECURITY.md](SECURITY.md).

## Problemas y sugerencias

Abrí un [issue](../../issues) contando qué pasó, qué versión de P-Rune tenés y qué versión de Windows.

## Otras apps

- [P-Rune Core](https://github.com/buccellaluciano/prune-core-app): P-Rune desde la consola, en un solo exe.
- [WMO](https://wmo.lbuccella.com): una isla dinámica para Windows 11.

---

© 2026 buccellaluciano
