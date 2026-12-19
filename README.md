# Portafolio de Emmanuel Silva

Sitio personal en español de [Emmanuel Silva (@Crossoby)](https://github.com/Crossoby). Presenta su formación, proyectos individuales y colaboraciones de Riwi, con enlaces a repositorios, aportes y contacto.

## Ver el sitio

Abre `index.html` directamente en un navegador. También puedes ejecutar `python -m http.server 8000` desde la raíz y visitar `http://localhost:8000`. El sitio funciona con HTML y CSS, sin instalación ni compilación.

## Qué se implementó

- Portada con la pantalla de acceso a Perplexity Bank. El enlace lleva a la ficha del proyecto grupal, donde se puede ampliar la captura y consultar los aportes individuales.
- Selección de proyectos con descripciones y enlaces al código. El archivo desplegable reúne ejercicios y trabajos de formación.
- Biografía, formación y enlaces de contacto por correo, teléfono y GitHub.
- Navegación por anclas, salto al contenido, foco visible y rejilla adaptable a tres, dos o una columna.

## Mantenimiento

El contenido está en `index.html`. Para destacar un proyecto, añade un artículo con la clase `project` dentro de `.grid`, siguiendo la estructura de Valhalla. Incluye su área, un enlace al repositorio, una descripción del trabajo y sus tecnologías. Para un ejercicio breve basta una entrada en la lista de `.archive`. Los enlaces de proyectos grupales deben identificar los aportes de Emmanuel.

Los estilos compartidos están en `styles.css`. Los colores de identidad se definen en `:root` con vino tinto `#941F3C`, marfil `#F8F5F0`, blanco `#FFFFFF`, carbón `#272324` y gris cálido `#635B5D`.

### Capturas y demos

Guarda cada captura en `assets/capturas/` como WebP. Las imágenes actuales miden 1200 × 750 px. Usa una vista con datos de demostración, describe su contenido en `alt` y conserva las dimensiones en el HTML para reservar su espacio mientras carga. Los enlaces de clase `preview` abren la imagen a tamaño completo.

Las capturas de Perplexity Bank, Animalia, Kora Estudio y la calculadora del DOM se tomaron desde el código de sus repositorios. Las demás muestran la demo pública enlazada en la ficha. Para incorporar una demo, comprueba que el enlace abre la interfaz en una ventana sin sesión y añade un enlace de clase `button demo` junto a la descripción del proyecto.

Antes de subir cambios, comprueba los enlaces de los proyectos, recorre el sitio con Tab y abre el archivo de ejercicios con Enter. Revisa en una pantalla estrecha que sigan siendo legibles los títulos y los enlaces de contacto.
