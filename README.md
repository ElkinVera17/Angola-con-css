Descripcion del proyecto
Angola Campus | ESPE es una plataforma web disenada como extension de MiESPE, orientada a fomentar la convivencia, el apoyo academico y el emprendimiento entre los estudiantes de la Universidad de las Fuerzas Armadas ESPE, sede Santo Domingo.

El sitio integra cuatro modulos principales:

ESPE Academico: Repositorio de examenes pasados, material de estudio y documentos academicos

ESPE Deportes: Gestion de eventos deportivos, torneos y actividades fisicas

ESPE Market: Marketplace estudiantil para compra y venta de productos

ESPE Members: Compartir suscripciones (Netflix, Spotify, etc.) para ahorrar costos

El nombre "Angola" hace referencia al sector donde se ubica la universidad, buscando crear un sentido de pertenencia y comunidad.

Estructura de carpetas
text
Angola-Campus-ESPE/
│
├── index.html                      # Pagina de login
├── Principal/
│   └── Angola.html                 # Pagina principal (dashboard)
│
├── pages/
│   ├── ESPEAcademic.html           # Modulo academico
│   ├── ESPEDeportes.html           # Modulo deportes
│   ├── ESPEMarket.html             # Modulo market
│   ├── ESPEMembers.html            # Modulo membresias
│   └── registro.html               # Registro de usuarios
│
├── Confirmacion/
│   └── Pdf_Descargado.html         # Pantalla de confirmacion de descarga
│
├── css/
│   ├── general.css                 # Estilos globales y normalizacion
│   ├── login.css                   # Estilos especificos del login
│   ├── registro.css                # Estilos del formulario de registro
│   ├── angola.css                  # Estilos de la pagina principal
│   ├── ESPEAcademic.css            # Estilos del modulo academico
│   ├── ESPEDeportes.css            # Estilos del modulo deportes
│   ├── ESPEMarket.css              # Estilos del modulo market
│   └── ESPEMembers.css             # Estilos del modulo membresias
│
├── img/                            # Imagenes del proyecto
│   ├── espe.png                    # Logo institucional
│   ├── Login/                      # Recursos del login
│   ├── Angola/                     # Recursos de pagina principal
│   ├── ESPEAcademic/               # Recursos modulo academico
│   ├── ESPEDeportes/               # Recursos modulo deportes
│   ├── ESPEMarket/                 # Recursos modulo market
│   └── ESPEMembers/                # Recursos modulo membresias
│
└── README.md                       # Este archivo
Tecnologias utilizadas
Tecnologia	Uso
HTML5	Estructura semantica del sitio
CSS3	Estilos visuales y maquetacion
Flexbox	Distribucion unidimensional (menu, tarjetas)
CSS Grid	Distribucion bidimensional (galeria de productos)
Font Awesome 6	Iconografia interactiva
Tecnicas de maquetacion implementadas
Box Model: Margenes y paddings unificados bajo la regla de 8px para consistencia visual.

Flexbox: Menu de navegacion con justify-content: space-evenly y flex-wrap, y tarjetas con flex-direction: column y margin-top: auto para altura uniforme.

CSS Grid: Galeria de "Productos mas vendidos" con grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)) para distribucion automatica responsiva.

Media queries: Ajustes puntuales para moviles y pantallas grandes.

Diseno responsivo: Adaptacion fluida a todos los tamanos de pantalla.

Caracteristicas destacadas
Estructura HTML semantica (header, nav, main, section, article, aside, footer)

Sistema de CSS modular (general + especifico por pagina)

Formularios con validacion (pattern, required, minlength, maxlength)

Menu de navegacion uniforme en todas las paginas

Tarjetas con altura consistente y botones alineados al fondo

Galeria responsiva con Grid

Iconografia interactiva con Font Awesome

Responsividad
El sitio se adapta a:

Moviles (menor a 700px): Tarjetas apiladas, menu envuelto, tablas con scroll horizontal

Tabletas (700px a 1200px): Distribucion flexible en 2 o 3 columnas

Escritorio (mayor a 1200px): Distribucion completa con imagenes mas grandes

Autor
Elkin Vera
Desarrollador y disenador del proyecto Angola Campus | ESPE.

Proyecto desarrollado como parte del aprendizaje de maquetacion web con HTML5 y CSS3, aplicando Box Model, Flexbox y Grid para la optimizacion de interfaces responsivas.


