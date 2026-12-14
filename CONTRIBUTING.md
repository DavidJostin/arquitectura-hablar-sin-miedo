# Cómo contribuir

## Ramas
- `main`: versión estable. **Nadie sube directo a `main`.**
- `develop`: integración del trabajo del equipo.
- Ramas de trabajo: `HSM-XX-descripcion` (XX = número de la tarea en Jira), creadas desde `develop`.
  - Ejemplo: `HSM-5-detectar-muletillas`

## Commits
Cada commit empieza con la clave de Jira:
```
HSM-5 detectar muletillas
```

## Pull requests
1. Sube tu rama y abre un PR **hacia `develop`**.
2. Llena la plantilla (clave de Jira y qué se hizo).
3. Se necesita **1 aprobación** de otro integrante para hacer merge.
4. `develop` pasa a `main` solo mediante PR (por ejemplo, al cerrar un sprint o entrega).

## Flujo rápido
```bash
git checkout develop && git pull
git checkout -b HSM-5-detectar-muletillas
# ...cambios...
git commit -m "HSM-5 detectar muletillas"
git push -u origin HSM-5-detectar-muletillas
# abrir PR hacia develop
```
