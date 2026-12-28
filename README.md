# Google-inspired Web Design

Una skill de [Edgardo Panchana](https://github.com/epanchanaf) para aplicar la estética de su [portafolio](https://epanchanaf.github.io/) a otros proyectos web. Incluye una paleta clara y otra oscura, tipografía fluida y criterios para diseñar componentes con inspiración en Google Developers y Material Design 3.

La composición se adapta al contenido. Una portada puede llevar un título grande y una ilustración geométrica. En un panel de trabajo, la prioridad es mantener visibles los datos, los filtros y las acciones.

## Instalar en Codex

En macOS o Linux, ejecuta una vez en la terminal con Git instalado.

```sh
git clone https://github.com/epanchanaf/google-inspired-web-design.git "$HOME/.codex/skills/google-inspired-web-design"
```

En Windows con PowerShell, usa este comando.

```powershell
git clone https://github.com/epanchanaf/google-inspired-web-design.git "$HOME\.codex\skills\google-inspired-web-design"
```

Si personalizaste `CODEX_HOME`, utiliza la carpeta `skills` de esa ubicación. También puedes descargar el ZIP desde GitHub y extraerlo en esa misma carpeta. Asegúrate de que el archivo quede en `skills/google-inspired-web-design/SKILL.md`.

Abre una conversación nueva en Codex. Si la skill todavía no aparece en el menú de `$`, reinicia Codex.

## Probar en tu proyecto

**Portada de un evento**

```text
Usa $google-inspired-web-design en la portada de la conferencia.
Destaca la fecha y la inscripción. Conserva el programa y los enlaces.
```

**Panel de administración**

```text
Usa $google-inspired-web-design en el panel de pedidos.
Mantén la tabla, los filtros y la paginación. Comprueba la vista móvil.
```

**Un solo componente**

```text
Usa $google-inspired-web-design solo en el formulario de registro.
Conserva las validaciones y revisa los estados de error en ambos temas.
```

## Qué incluye

- [SKILL.md](SKILL.md) contiene las instrucciones que sigue el agente.
- [assets/theme.css](assets/theme.css) define variables CSS con el prefijo `--gwd-`. Puedes copiarlas a tu sistema de diseño. El archivo no carga fuentes ni modifica estilos globales.
- [agents/openai.yaml](agents/openai.yaml) aporta el nombre y la sugerencia de uso en Codex.

Para actualizar una instalación hecha con Git en la ruta predeterminada de macOS o Linux, ejecuta lo siguiente.

```sh
git -C "$HOME/.codex/skills/google-inspired-web-design" pull --ff-only
```

## English quick start

This independent agent skill adapts a Google-inspired visual style to websites, dashboards and individual components. Clone the repository into your Codex skills directory using the command above, then start a new conversation and try this prompt.

```text
Use $google-inspired-web-design to restyle my product page.
Keep the existing brand, content and checkout flow. Check both themes.
```

## Licencia y autoría

Creada por [Edgardo Panchana](https://epanchanaf.github.io/) y publicada bajo la [licencia MIT](LICENSE). Proyecto independiente, sin afiliación con Google. Las fuentes, marcas, fotografías y logotipos de terceros quedan fuera de esta distribución.
