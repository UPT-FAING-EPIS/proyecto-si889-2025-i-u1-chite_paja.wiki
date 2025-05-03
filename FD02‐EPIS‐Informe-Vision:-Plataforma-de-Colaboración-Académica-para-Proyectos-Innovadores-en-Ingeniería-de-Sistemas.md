<center>

![logo-upt](https://github.com/user-attachments/assets/eace747e-49e7-4fec-be32-7a67883385cc)

**UNIVERSIDAD PRIVADA DE TACNA**

**FACULTAD DE INGENIERIA**

**Escuela Profesional de Ingeniería de Sistemas**


**Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas**

Curso: **Patrones de Software**

Docente: **Mag. Patrick José Cuadros Quiroga**

**Integrantes:**

Brian Danilo Chite Quispe (2021070015)

Piero Alexander Paja de la Cruz (2020067576)

Mary Luz Chura Ticona (2019065163)

**Tacna – Perú**

**2025**

 

</center>
<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

|CONTROL DE VERSIONES||||||
| :-: | :- | :- | :- | :- | :- |
|Versión|Hecha por|Revisada por|Aprobada por|Fecha|Motivo|
|1\.0|MPV|ELV|ARV|10/10/2020|Versión Original|



**Sistema Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas**

**Documento de Visión**

**Versión {1.0}**

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

|CONTROL DE VERSIONES||||||
| :-: | :- | :- | :- | :- | :- |
|Versión|Hecha por|Revisada por|Aprobada por|Fecha|Motivo|
|1\.0|MPV|ELV|ARV|2/05/2025|Versión Original|



# 1. Introducción

## 1.1 Propósito

El propósito es desarrollar una Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas, facilitando la interacción entre estudiantes, docentes e investigadores. La plataforma permitirá compartir conocimientos, gestionar proyectos colaborativos y fomentar la innovación en el ámbito de la Ingeniería de Sistemas.

## 1.2 Alcance

Este informe abarca el desarrollo y funcionalidad de la Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas. Se tratarán los siguientes puntos:

- Características y herramientas de la plataforma para la gestión de proyectos colaborativos.
- Tipos de usuarios que participarán (estudiantes, docentes e investigadores).
- Funcionalidades para compartir conocimientos y recursos académicos.
- Beneficios esperados en la formación académica y en la innovación en Ingeniería de Sistemas.

## 1.3 Definición, Siglas y Abreviaturas

- **PCAPIIS**: Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas.
- **Proyecto Innovador**: Iniciativa académica o de investigación que busca desarrollar soluciones tecnológicas novedosas.
- **Usuario**: Persona registrada en la plataforma (estudiante, docente o investigador).
- **Repositorio de Conocimiento**: Espacio para compartir documentos, artículos, códigos y recursos académicos.
- **Gestión de Proyectos**: Herramientas para planificación, seguimiento y colaboración en proyectos.

## 1.4 Referencias

- Documento de Especificación de Requerimientos – SRS
- Documento de Arquitectura de Software – SAD
- Documento de Informe de Factibilidad

## 1.5 Visión General

Este documento describe el propósito, alcance, características y restricciones de la plataforma, junto con los perfiles de usuario y funcionalidades para la gestión y desarrollo de proyectos colaborativos académicos.

## 1.6 Posicionamiento

### 1.6.1 Oportunidad de negocio

Fortalece la interacción entre estudiantes, docentes e investigadores, mejora la formación académica mediante aprendizaje colaborativo, y posiciona a la institución como referente en innovación.

### 1.6.2 Definición del problema

No existe una plataforma estructurada que facilite la colaboración académica y la gestión de proyectos innovadores, lo que limita la visibilidad, el intercambio de conocimientos y la conexión con el sector externo.

### 1.6.3 Descripción de los interesados y usuarios

#### Interesados

| Interesados             | Representante            | Papel                                               |
|-------------------------|--------------------------|------------------------------------------------------|
| Brian Danilo Chite      | Jefe de proyecto         | Gestión y supervisión del desarrollo de la plataforma |
| Mary Luz Ticona         | Analista y programador   | Diseño y desarrollo de la plataforma                 |
| Piero Paja de la Cruz   | Analista y programador   | Desarrollo de módulos y funcionalidades específicas  |

#### Usuarios

| Nombre                        | Descripción                                                                 |
|------------------------------|------------------------------------------------------------------------------|
| Docentes de Ingeniería       | Supervisan proyectos, comparten conocimiento y fomentan innovación          |
| Estudiantes de Ingeniería    | Desarrollan proyectos, comparten ideas y colaboran con otros usuarios       |
| Investigadores               | Comparten estudios, colaboran y acceden a recursos académicos               |
| Empresas y organizaciones    | Conocen proyectos, identifican talento y establecen vínculos académicos     |

---

# 2. Entorno de usuario

La plataforma será utilizada por estudiantes, docentes, investigadores y empresas interesadas en innovación tecnológica y colaboración académica.

---

# 3. Perfiles de Interesados

## Jefe de Proyecto

- **Representante**: Jefe de proyecto
- **Descripción**: Encargado de supervisar la gestión y desarrollo de la plataforma.
- **Tipo**: Líder del proyecto
- **Responsabilidades**: Supervisión, cumplimiento de objetivos, coordinación del equipo.
- **Criterios de éxito**: Tiempo, funcionalidad y satisfacción del usuario final.
- **Implicación**: Revisor de requisitos, supervisor del desarrollo.
- **Entregables**: Ninguno

## Docentes de la EPIS

- **Representante**: Docentes
- **Descripción**: Orientan a estudiantes y fomentan proyectos.
- **Tipo**: Apoyo del proyecto
- **Responsabilidades**:
  - Guiar la planificación y ejecución de proyectos
  - Facilitar conocimientos técnicos y metodológicos
  - Fomentar innovación y aprendizaje basado en proyectos
- **Criterios**: Calidad de proyectos, impacto académico y aplicabilidad.
- **Implicación**: Mentoría y supervisión
- **Entregables**: Ninguna

---

# 4. Perfiles de Usuarios

## Estudiantes de Ingeniería de Sistemas

- **Descripción**: Futuros profesionales que desarrollan proyectos y colaboran con docentes/investigadores.
- **Tipo**: Beneficiarios
- **Responsabilidades**:
  - Crear y desarrollar proyectos
  - Colaborar en iniciativas académicas
  - Adquirir experiencia práctica
- **Criterios**: Accesibilidad, colaboración y conexión con otros actores
- **Implicación**: Principales usuarios
- **Entregables**: Ninguno

---

# 5. Necesidades de Interesados y Usuarios

| Necesidades | Prioridad | Inquietudes | Solución Actual | Solución Propuesta |
|------------|-----------|-------------|------------------|---------------------|
| Espacio de colaboración para proyectos | Alta | Falta de entorno estructurado | Uso de correos, WhatsApp, reuniones | Plataforma centralizada de colaboración |
| Asesoramiento y mentoría | Alta | Retroalimentación informal o ausente | Consultas informales o búsquedas sin guía | Espacios de mentoría estructurados |
| Compartir recursos | Media | No hay repositorio centralizado | Google Drive, GitHub, documentos sueltos | Repositorio integrado en la plataforma |
| Difusión de proyectos | Alta | Falta de visibilidad externa | Publicaciones aisladas o internas | Espacio para difusión de proyectos destacados |
| Conexión entre actores | Alta | Comunicación inefectiva | Búsqueda manual en redes/eventos | Perfiles con búsqueda por habilidades e intereses |

# 5. Vista General del Producto

## 5.1. Perspectiva del Producto

La Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas (**PCAPIIS**) es una herramienta estratégica que impulsa la innovación y la colaboración en el entorno universitario. Centraliza la gestión de proyectos académicos e integra a estudiantes, docentes y profesionales, mejorando la formación académica y fortaleciendo el vínculo universidad-industria.

La plataforma visibiliza los proyectos estudiantiles, creando una vitrina de talento consultable por empresas e instituciones, lo que mejora la empleabilidad de los egresados y posiciona a la EPIS de la UPT como líder en innovación académica.

## 5.2. Resumen de Capacidades

- **Gestión de Proyectos Académicos**  
  Registro, organización y seguimiento de proyectos, facilitando planificación y cumplimiento de objetivos.

- **Comunicación y Colaboración en Tiempo Real**  
  Herramientas como mensajería, foros, videoconferencias y notificaciones para una comunicación efectiva.

- **Interoperabilidad con Recursos Académicos**  
  Integración con bibliotecas virtuales, bases de datos científicas y repositorios institucionales.

- **Seguimiento del Rendimiento y Resultados**  
  Herramientas analíticas para evaluar participación y desempeño académico con reportes y métricas.

- **Entorno Personalizado y Seguro**  
  Acceso seguro y adaptado al rol del usuario con historial y materiales compartidos.

## 5.3. Suposiciones y Dependencias

1. Acceso estable a Internet por parte de los usuarios.
2. Participación activa de la comunidad académica.
3. Soporte institucional y técnico continuo.
4. Acceso a recursos digitales académicos.
5. Cumplimiento de políticas de seguridad y privacidad.

# 6. Costos y Precios

La implementación se basa en tecnologías de bajo costo, centrando la inversión en desarrollo, integración y capacitación. Se usará software de código abierto y servicios gratuitos o accesibles. Los costos se detallarán en el estudio de factibilidad.

# 7. Licenciamiento e Instalación

- **Licencia:** Código abierto bajo licencia MIT.
- **Instalación:** Entorno web, compatible con múltiples dispositivos y navegadores.

## Requisitos de Instalación

**Software:**
- Python 3.8+
- Librerías: Flask, Django, Pandas, NumPy, Matplotlib
- MySQL
- Visual Studio Code
- pip
- Git

**Hardware:**
- Procesador: Intel Core i5 o superior
- RAM: 8 GB+
- Disco: 10 GB libres
- OS: Windows 10/11

# 8. Características del Producto

## Gestión de Perfiles Académicos
- Creación y gestión de perfiles para estudiantes y egresados.
- Integración con plataformas externas para importar logros y experiencias.

## Colaboración en Proyectos Académicos
- Espacios de trabajo colaborativo.
- Herramientas de comunicación: foros, chats, videollamadas.

## Análisis de Desempeño Académico
- Métricas de evolución del rendimiento estudiantil.
- Reportes detallados por usuario.

## Recomendaciones Personalizadas
- Sugerencias de cursos y oportunidades laborales.
- Ajustes curriculares según tendencias del mercado.

## Código Abierto y Escalable
- Licencia MIT.
- Diseño escalable para soportar mayor funcionalidad y usuarios.

# 9. Restricciones

## Gestión de Datos Académicos
- Dependencia de datos precisos y actualizados.
- Posible falta de estandarización de calificaciones e historiales.

## Dependencia de Herramientas de Terceros
- Requiere Python y VS Code para desarrollos futuros.

## Comunicación y Colaboración
- Dependencia de plataformas externas (Zoom, Teams).
- Limitaciones por conectividad a Internet.

## Procesamiento y Rendimiento
- Afectado por volumen de usuarios y datos.
- Requiere infraestructura adecuada para alta demanda.

# 10. Rangos de Calidad

## Precisión de los Datos Académicos
- 98% de precisión mínima esperada.
- Validación automática de datos.

## Eficiencia de Procesamiento
- Capacidad: 1000 registros por minuto.
- Carga de páginas: ≤ 3 segundos.

## Compatibilidad y Escalabilidad
- Soporte multiplataforma (Windows).
- Soporte de módulos adicionales sin pérdida de rendimiento.

## Usabilidad
- Interfaz intuitiva y adaptable (PC, móvil, tablet).
- Navegación clara y amigable.

## Seguridad y Privacidad
- Cumplimiento de normas como GDPR.
- Cifrado de contraseñas y autenticación segura.

== Precedencia y Prioridad ==

La implementación de la Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas (PCAPIIS) requiere una secuencia de desarrollo basada en la prioridad funcional de sus componentes. Las tareas se han clasificado de la siguiente manera:

=== Alta prioridad ===

* '''Desarrollo de la arquitectura de la plataforma''':  
  Consiste en definir la estructura general del sistema, estableciendo los módulos fundamentales como la autenticación de usuarios, los foros académicos, la gestión de recursos compartidos y herramientas de interacción. Este diseño servirá como la base técnica y lógica para el resto de la plataforma.

* '''Registro y gestión de usuarios''':  
  El sistema debe permitir la creación de perfiles para estudiantes, docentes y egresados, asegurando el acceso personalizado y seguro. Este paso es fundamental para habilitar las funciones de colaboración y personalización de la experiencia del usuario.

* '''Implementación de herramientas colaborativas''':  
  Deben integrarse funcionalidades como foros temáticos, mensajería interna, subida y descarga de documentos, y espacios para proyectos compartidos. Estas herramientas son esenciales para promover la interacción entre los miembros de la comunidad académica.

=== Media prioridad ===

* '''Módulo de gestión de contenidos académicos''':  
  Este módulo facilitará la publicación y categorización de recursos educativos, como artículos, investigaciones y presentaciones. Su objetivo es fortalecer el intercambio de conocimientos entre los miembros de la comunidad académica.

* '''Seguimiento y análisis de participación''':  
  Una vez que la plataforma esté operativa, se debe incorporar un sistema de monitoreo para medir la actividad de los usuarios. Esto permitirá ajustar la plataforma a las necesidades reales de los usuarios y mejorar la experiencia académica.

== Conclusiones ==

La implementación de la Plataforma de Colaboración Académica para Proyectos Innovadores en Ingeniería de Sistemas (PCAPIIS) responde a la necesidad de fortalecer el trabajo colaborativo y la difusión de iniciativas académicas y tecnológicas dentro de la Escuela Profesional de Ingeniería de Sistemas de la UPT.

Se evidenció una carencia de espacios digitales que promuevan el intercambio activo de conocimientos, experiencias y avances en proyectos, lo que limita el potencial de innovación, la integración entre estudiantes y docentes, y la visibilidad del talento académico.

PCAPIIS ofrece una solución accesible y escalable que fomenta la participación académica, la co-creación de contenido y la retroalimentación continua entre sus usuarios. Contribuye directamente al desarrollo de competencias profesionales y a la mejora del aprendizaje autónomo y colaborativo.

Finalmente, la plataforma se presenta como una herramienta estratégica que puede integrarse al ecosistema académico de la UPT, permitiendo una mayor proyección de los proyectos estudiantiles, fortaleciendo la cultura de innovación y mejorando la conexión entre la universidad y su entorno profesional.

== Recomendaciones ==

* '''Integrar la plataforma PCAPIIS en el plan académico''':  
  Se recomienda promover el uso de la plataforma en los cursos, seminarios y proyectos de investigación de la Escuela Profesional de Ingeniería de Sistemas.

* '''Fomentar la participación constante de estudiantes y docentes''':  
  Es necesario incentivar la participación activa mediante recompensas académicas como reconocimiento de proyectos destacados, certificaciones internas y difusión de iniciativas exitosas.

* '''Establecer una política de actualización y mantenimiento continuo''':  
  Es fundamental garantizar la funcionalidad y adaptabilidad tecnológica de la plataforma mediante actualizaciones periódicas, para asegurar su escalabilidad y respuesta ante nuevas demandas.

* '''Promover la colaboración con instituciones externas''':  
  Se debe fomentar la cooperación con empresas tecnológicas, universidades aliadas y comunidades de desarrolladores, para enriquecer los proyectos con experiencias reales del entorno profesional.

* '''Implementar módulos de evaluación y retroalimentación''':  
  Es importante incluir un sistema de evaluación que permita a los usuarios recibir comentarios constructivos sobre sus propuestas, facilitando la mejora continua de los proyectos académicos.

