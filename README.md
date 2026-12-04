# 271ciclo4

{{DESCRIPCION_CORTA}} Repositorio del Proyecto Integrador del Ciclo 4 (ADS + BD2 + LP2).

## Cursos integrados

| Sigla | Curso | Producto |
|---|---|---|
| ADS | Análisis y Diseño de Sistemas de Información | {{PRODUCTO_ADS}} |
| BD2 | Base de Datos II | {{PRODUCTO_BD2}} |
| LP2 | Lenguaje de Programación II | {{PRODUCTO_LP2}} |

## Estructura

```text
.
|-- .github/workflows/    publica el sitio en GitHub Pages
|-- ads/               código y entregables de ADS
|-- bd2/               código y entregables de BD2
|-- lp2/               código y entregables de LP2
|-- docs/
|   |-- index.md          integración curricular del ciclo
|   |-- proyecto-integrador/
|   |-- ads/           index, sílabo y sesiones S1-S16
|   |-- bd2/           index, sílabo y sesiones S1-S16
|   |-- lp2/           index, sílabo y sesiones S1-S16
|-- overrides/
`-- mkdocs.yml
```

## Arranque rápido en DEV

```powershell
{{COMANDO}}
```

## Repositorios del periodo 2027-1

| Repositorio | Cuándo usarlo |
|---|---|
| [`271siglacurso-corp-proyecto`](https://github.com/upeu271/271siglacurso-corp-proyecto) | Proyecto sello: un repositorio por curso. Cambia `siglacurso` por la sigla del curso (`271dist`). |
| [`271ciclo3-corp-bomstart`](https://github.com/upeu271/271ciclo3-corp-bomstart) | Proyecto integrador: REQ + BD1 + LP1 en un solo repositorio. |
| [`271ciclo4-corp-bomerp`](https://github.com/upeu271/271ciclo4-corp-bomerp) | Proyecto integrador: ADS + BD2 + LP2 en un solo repositorio. |

## Nombre de los repositorios

```text
Docente:  <periodo><ciclo o sigla>-corp-<proyecto>
Alumno:   <periodo><ciclo o sigla>-<campus>-<proyecto>
```

| Parte | Qué es | Ejemplos |
|---|---|---|
| `<periodo>` | Año con 2 dígitos y semestre | `271` = 2027-1 |
| `<ciclo o sigla>` | `ciclo3` o `ciclo4` si es proyecto integrador; la sigla del curso si es proyecto sello | `ciclo4`, `dist` |
| `corp` / `<campus>` | El segundo tramo dice de quién es: `corp` (corporativo) es el repo del docente: un solo material para Lima, Juliaca y Tarapoto, que sirve de plantilla; el campus (`lim`, `jul`, `tpp`) es de un grupo | `corp`, `jul`, `lim`, `tpp` |
| `<proyecto>` | Nombre del proyecto, en minúsculas | `bomerp`, `kerp` |

| Quién | Ejemplo |
|---|---|
| Docente | `271ciclo4-corp-bomerp` |
| Alumno | `271ciclo4-jul-kerp` |

La organización del periodo es `upeu<periodo>` (`upeu271`). La sección y el número de grupo van en los topics del repositorio (`seccion-g1`, `grupo-<numero>-<nombre-proyecto>`).

## Cómo crear el repositorio

### Docente

El repositorio `corp` es un solo material para Lima, Juliaca y Tarapoto, y es la plantilla de los grupos.

1. En la organización `upeu271`, el repositorio se llama `271ciclo4-corp-<proyecto>` (ejemplo: `271ciclo4-corp-bomerp`).
2. En *Settings → General*, marca **Template repository**.
3. En `mkdocs.yml`, revisa `site_name`, `site_url` y `repo_url`.
4. Da acceso a los docentes de las sedes con un equipo de la organización; cada cambio entra por *pull request*.

### Estudiante

Un repositorio por grupo.

1. Abre el repositorio `corp` del docente y elige **Use this template → Create a new repository**.
2. Ponle de nombre `271ciclo4-<campus>-<proyecto>` (ejemplo: `271ciclo4-jul-kerp`). Campus: `lim`, `jul` o `tpp`. El proyecto va en minúsculas y sin espacios.
3. Créalo en la cuenta de un integrante del grupo, como público, y agrega a los demás en *Settings → Collaborators*.
4. En `mkdocs.yml`, cambia `site_name` por el nombre de tu proyecto, y `site_url` y `repo_url` por los de tu repositorio:

    ```yaml
    site_name: "KERP"
    site_url: "https://<usuario>.github.io/271ciclo4-jul-kerp/"
    repo_url: "https://github.com/<usuario>/271ciclo4-jul-kerp"
    ```

5. Agrega los topics del repositorio (en la portada, junto a *About*), con los datos de tu grupo:

    ```text
    campus-juliaca
    semestre-2027-1
    linea-software
    tipo-pi
    ads
    bd2
    lp2
    seccion-g1
    grupo-<numero>-<nombre-proyecto>
    ```

6. Sube tus cambios a `main`. Cuando termine la acción en *Actions*, activa *Settings → Pages* sobre la rama `gh-pages`.
7. Entrega a tu docente el enlace del repositorio y el del sitio.

## Cómo usar la plantilla

1. Copia esta carpeta y renómbrala como tu repositorio.
2. Busca `{{` en todo el proyecto y reemplaza cada marcador. Los que se repiten (curso, unidades, productos) se reemplazan con "reemplazar en todos los archivos".
3. Renombra los archivos `S0N_Tema.md` con el tema real y actualiza `mkdocs.yml`.
4. Borra los comentarios `<!-- ... -->` cuando ya no los necesites (no se ven en el sitio).
5. Prueba el sitio con `mkdocs serve`.

La evaluación de la Unidad I está en S5. Si tu sílabo la pone en S6, intercambia los archivos y ajusta `mkdocs.yml`.

## Sílabos

- `silabo_<sigla>_2026_2.md`: vigente y publicado.
- `silabo_<sigla>_2027_1.md`: borrador en revisión. Está en `.gitignore` y fuera del menú. Al aprobarse: quita el aviso del archivo, borra la línea del `.gitignore` y descomenta su entrada en `mkdocs.yml`.
