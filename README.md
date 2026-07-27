# Facyca — Descargas (ejecutables)

Distribución de los **ejecutables** de Facyca. El código fuente vive en un repositorio privado
aparte; acá están **solo** los binarios listos para usar.

## Descargar

Última versión → **[Releases](../../releases/latest)**

| Ejecutable | Para | Tamaño |
|---|---|---|
| `admin.exe` | PC del admin: servidor + base de datos + panel de administración. | ~94 MB |
| `operario.exe` | Tótem de sector: kiosco de operario. | ~10 KB |
| `tablero.exe` | Tótem de avance: dashboard sin login. | ~10 KB |

## Cómo se usa

- **`admin.exe`** va en la PC del admin (la que tiene la base de datos). Ejecutalo desde una
  carpeta fija (ej. `C:\Facyca\`); la base se crea en `data\` al lado.
- **`operario.exe`** y **`tablero.exe`** van en los tótems. **Encuentran el servidor solos** en la
  red (autodescubrimiento). Opcional: un `sector.txt` al lado de `operario.exe` para fijar el sector.

Los ejecutables no requieren instalar nada más.
