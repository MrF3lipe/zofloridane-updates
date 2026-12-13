# zofloridane-updates

version.json (main) que lee la app Zofloridane; APK en Releases `v<versión>-<code>`.

## Actualización obligatoria u opcional

Se decide al publicar la versión, en su `version.json`. No hay selector en el panel ni en la app.

**Opcional** (lo normal): no pongas nada. La app muestra «Actualización disponible» con «Ahora no».

**Obligatoria**: añade una línea `"obligatoria": true` debajo de `"app"`:

```json
{
  "format": 1,
  "app": "com.zofloridane.zofloridane",
  "obligatoria": true,
  "variants": { "universal": { "version": "3.0.16", "versionCode": 98, "...": "..." } }
}
```

Con `tools/make_update.py` (repo de la app): añade `--obligatoria` al comando y la escribe sola.

### Pasos
1. Genera `version.json` con `--obligatoria` (o pon la línea a mano).
2. Sube el release Latest y el `version.json` a `main`, como siempre.
3. Comprueba: `curl -s https://raw.githubusercontent.com/MrF3lipe/zofloridane-updates/main/version.json | grep obligatoria`.

### Qué hace la app (3.0.16+98 en adelante)
| Caso | Resultado |
|---|---|
| Con la línea, instalación de GitHub con versionCode menor | Pantalla «Actualiza la app». Descarga e instala; no deja volver atrás |
| Con la línea, instalación de Play con versionCode menor | La misma pantalla; el botón abre la ficha de Play |
| Con la línea, versionCode igual o mayor | Nada |
| Sin la línea (o `false`) | Solo el aviso «Actualización disponible» con «Ahora no» |
| Sin red, o version.json ilegible | No bloquea; se queda lo último que se supo |

### Ojo
- Bloquea a toda versión con versionCode menor que el de esta release.
- Al publicar otra versión después, deja la línea si todavía quieres forzar; si la quitas, vuelve a ser opcional para todos.
- Marca una versión como obligatoria en Play solo cuando ya esté publicada en Play.
- Las apps anteriores a 3.0.16+98 no leen esta línea.
- Opcional, solo para quien lea el release: escribe «Actualización obligatoria» en la primera línea de las notas. La app no lee las notas.

## Mantenimiento
Se activa en el panel (Ajustes › App), no aquí.
