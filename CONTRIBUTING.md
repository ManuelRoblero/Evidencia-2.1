# Guía de contribución

[← Volver al README](README.md)

Gracias por contribuir a TuEquilibrio. El proyecto usa dos ramas principales y *pull requests* para cada cambio:

| Rama | Uso |
|---|---|
| `master` | Versión estable, lista para producción. Solo recibe cambios desde `develop`. |
| `develop` | Integración del trabajo en curso. Recibe las ramas de cada tarea. |
| `feature/...`, `fix/...`, `docs/...` | Una rama por tarea (issue). |

## 1. Clonar el repositorio

```bash
git clone https://github.com/ManuelRoblero/Evidencia-2.1.git
cd Evidencia-2.1
```

Prepara el ambiente siguiendo la sección [Instalación del README](README.md#3-instalación).

## 2. Elegir una tarea

Toma un issue del [tablero del proyecto](https://github.com/users/ManuelRoblero/projects/2) o de la lista de [issues](https://github.com/ManuelRoblero/Evidencia-2.1/issues). Asígnatelo y muévelo a **In Progress**.

## 3. Crear una rama nueva

Siempre parte de `develop` actualizado:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/exportar-reportes
```

Nombres sugeridos: `feature/` para funciones nuevas, `fix/` para correcciones y `docs/` para documentación.

## 4. Hacer los cambios

- Sigue el estilo del código existente; puedes formatear con `vendor/bin/pint`.
- Agrega o actualiza pruebas en `tests/Feature/`.
- Antes de guardar, ejecuta las pruebas:

  ```bash
  php artisan test
  ```

- Haz *commits* pequeños con mensajes claros en español, y menciona el issue:

  ```bash
  git add .
  git commit -m "Agrega exportación de reportes a Excel (closes #34)"
  ```

- **Nunca subas** `.env`, `vendor/`, `node_modules/` ni la base de datos.

## 5. Enviar el pull request

```bash
git push -u origin feature/exportar-reportes
```

1. En GitHub aparecerá el botón **Compare & pull request**.
2. Elige **base: `develop`** ← **compare: tu rama**.
3. Escribe qué cambiaste, cómo probarlo y `Closes #N` para cerrar el issue automáticamente.
4. Presiona **Create pull request**.

## 6. Esperar el merge

1. **GitHub Actions** ejecuta las pruebas automáticamente; deben quedar en verde ✅.
2. El responsable del proyecto revisa el código y puede pedir cambios. Si los pide, haz los cambios en la misma rama y súbelos con `git push`; el pull request se actualiza solo.
3. Cuando se aprueba, se hace **merge** a `develop` y la rama de la tarea se puede borrar.

## 7. Liberar una versión

Al cerrar un milestone (Beta, RC, GA), se abre un pull request de **`develop` → `master`**. Después del merge se crea una etiqueta y un *release* en GitHub (por ejemplo `v1.0.0`).

## Reportar errores

Abre un [issue](https://github.com/ManuelRoblero/Evidencia-2.1/issues/new) con: qué hiciste, qué esperabas, qué pasó, y una captura de pantalla si es posible. Usa la etiqueta `bug`.
