# Bitácora Forense

Sitio de bitácora de laboratorio de informática forense. Generado con
[Hugo](https://gohugo.io/) y publicado en GitHub Pages.

Los contenidos son ejercicios sobre evidencia simulada o datasets públicos.

## Requisitos

- **Hugo Extended** ≥ 0.146
- Git

Instalación en Windows:

```powershell
winget install --id Hugo.Hugo.Extended -e
```

## Desarrollo local

```powershell
hugo server -D
```

Abre http://localhost:1313/

## Escribir un caso nuevo

```powershell
hugo new content bitacora/nombre-del-caso.md
```

El arquetipo ya trae la estructura fija: objetivo, entorno, dataset,
procedimiento, evidencia, hallazgos, limitaciones, qué haría distinto y
referencias.

La sección **Limitaciones** no es opcional. Es la que distingue un informe de
una anécdota.

## Publicar

```powershell
git add .
git commit -m "feat: caso 01 - adquisicion y verificacion de integridad"
git push
```

El workflow `.github/workflows/hugo.yml` construye y despliega solo.

## Configuración inicial (una sola vez)

1. Crear el repositorio `bitacora-forense` en GitHub.
2. En **Settings → Pages**, elegir **Source: GitHub Actions**.
3. Editar `hugo.toml` y reemplazar:
   - `baseURL` → `https://TU-USUARIO.github.io/bitacora-forense/`
   - `params.author` → tu nombre
   - `params.github` → tu perfil
4. Hacer el primer push a la rama `main`.

## Estructura

```
content/
  _index.md              Portada
  sobre-mi.md            Perfil
  laboratorio.md         Cómo está armado el entorno
  informes.md            Índice de informes
  bitacora/              Los casos
layouts/
  baseof.html            Shell del sitio
  home.html              Portada
  list.html              Listados
  single.html            Artículo
static/css/main.css      Estilos
archetypes/default.md    Plantilla de caso nuevo
```

## Reglas de publicación

- Nada de casos reales, ni capturas de expedientes.
- Nada de datos personales, propios o de terceros.
- No presentarse como perito: el rol lo asigna un tribunal o un registro.
- No dar asesoramiento legal.
- No publicar muestras de malware.
- Aclarar siempre que son ejercicios sobre evidencia simulada o pública.

## Nota sobre privacidad

El sitio es público y queda asociado a tu nombre. No publiques DNI, domicilio,
teléfono, lugar de trabajo ni el detalle de concursos en los que te estés
inscribiendo. Alcanza con describir la formación y el trabajo técnico.
