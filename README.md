<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-oscuro.svg">
  <img src="assets/banner-claro.svg" alt="Johan Esteban García Bautista · Datos que muestran de dónde sale cada cifra, y cómo se comprobó." width="100%">
</picture>

Físico (Universidad de los Andes) y analista de datos en Bogotá. Construyo herramientas de datos en las que **cada cifra muestra de dónde sale y cómo se comprobó**. Busco roles actuariales y de datos en seguros y banca.

*Physicist and data analyst in Bogotá. I build data tools where every number shows its source and how it was checked. Open to actuarial and data roles in insurance and banking.*

**[Portafolio · Portfolio](https://johangb.github.io)** · [English](https://johangb.github.io/en/) · [CV (ES)](https://johangb.github.io/cv/GarciaJohan_CV_Data.pdf) · [CV (EN)](https://johangb.github.io/cv/GarciaJohan_CV_Data_EN.pdf)

### Proyectos · Projects

Cada portada lleva a la historia del proyecto, algo para probar y sus resultados. *Each cover opens the story of the project, something to try and its results.*

<p>
<a href="https://johangb.github.io/proyectos/mercado-al-dia.html"><img src="https://johangb.github.io/assets/historias/mercado-al-dia-es-mini.jpg" width="32%" alt="NowMarket"></a>
<a href="https://johangb.github.io/proyectos/vektor-fx.html"><img src="https://johangb.github.io/assets/historias/vektor-fx-es-mini.jpg" width="32%" alt="Vektor FX"></a>
<a href="https://johangb.github.io/proyectos/futbol.html"><img src="https://johangb.github.io/assets/historias/futbol-es-mini.jpg" width="32%" alt="Probabilidades de fútbol"></a>
<a href="https://johangb.github.io/proyectos/billive.html"><img src="https://johangb.github.io/assets/historias/billive-es-mini.jpg" width="32%" alt="Billive"></a>
<a href="https://johangb.github.io/proyectos/leaveby.html"><img src="https://johangb.github.io/assets/historias/leaveby-es-mini.jpg" width="32%" alt="LeaveBy"></a>
<a href="https://johangb.github.io/proyectos/nomina-clara.html"><img src="https://johangb.github.io/assets/historias/nomina-clara-es-mini.jpg" width="32%" alt="Nómina Clara"></a>
<a href="https://johangb.github.io/proyectos/mycents.html"><img src="https://johangb.github.io/assets/historias/mycents-es-mini.jpg" width="32%" alt="MyCents"></a>
<a href="https://johangb.github.io/proyectos/seguimiento-de-mirada.html"><img src="https://johangb.github.io/assets/historias/seguimiento-de-mirada-es-mini.jpg" width="32%" alt="Seguimiento de mirada"></a>
<a href="https://johangb.github.io/proyectos/huella.html"><img src="https://johangb.github.io/assets/historias/huella-es-mini.jpg" width="32%" alt="Quietwatch"></a>
</p>

| Proyecto | Qué resuelve | Cifra principal | Pruebas en CI |
|---|---|---|---:|
| [NowMarket](https://github.com/JohanGB/NowMarket) | Precios mayoristas mensuales de alimentos (DANE): qué está barato y cuánto costará el próximo mes | Error típico de **9,7 %** a 1 mes con rango del 80 % (cobertura 80,6 %; ingenuo calibrado, auditado) | 74 (Windows: 71 + 3 omitidas) |
| [Vektor FX](https://github.com/JohanGB/laboratorio-escenarios) | Dólar y otras seis divisas frente al peso: qué rango es razonable esperar y qué tan confiable es | CRPS/base **0,977** para el dólar a 1 día, en una prueba prerregistrada; en la segunda, mejora confirmada en 5 de 6 divisas. A plazos más largos no se confirmó | más de 500 |
| [Probabilidades de fútbol](https://github.com/JohanGB/futbol) | Qué tan probable es cada resultado en cinco ligas de Europa; [pronósticos publicados antes del partido](https://johangb.github.io/demo/futbol.html) | **8,5 %** menos error que las frecuencias de cada liga al decir quién gana, en una prueba prerregistrada de 3.504 partidos | 153 |
| [Billive](https://github.com/JohanGB/billive) | Facturas DIAN + extractos bancarios: gasto real, costo de las cuentas y deducción del 1 % en renta | **9 chequeos** por factura, trazabilidad SHA-256 | 168 (5 se omiten en CI) |
| [LeaveBy](https://github.com/JohanGB/LeaveBy) | A qué hora salir para llegar a tiempo en TransMilenio; [histórico de validaciones 2020–2026](https://www.kaggle.com/datasets/johanegarciabautista/leaveby-validaciones-historico) publicado | **8.495 archivos** diarios agregados, 40 días con problemas confirmados en la fuente | 164 (locales) |
| [Nómina Clara](https://github.com/JohanGB/nomina-clara) | Recargos, horas extra y liquidación según la Ley 2466 | **55 reglas** con vigencia y fuente; 63 de sus 67 versiones, verificadas en el texto oficial | 203 |
| [MyCents](https://github.com/JohanGB/App_HomeFinance) | Finanzas personales local-first (Windows y Android) con respaldo seguro en Google Drive | Vista mensual en **11 ms** sobre un millón de gastos | 245 |
| [Seguimiento de mirada](https://github.com/JohanGB/visual-follower) | Gaze tracking con webcam, 100 % local | Error de **532 → 87 px** con la cabeza girada 20° (simulación) | 85 |
| [Quietwatch](https://github.com/JohanGB/quietwatch) | Profiler pasivo de solo lectura: consumo por aplicación y fugas de memoria | **0 ms** de CPU en 5 min de modo Gaming (VM Linux) | 117 (Windows: 119) |

Cada repositorio tiene README en español e inglés, sus limitaciones publicadas y la página de detalle en el [portafolio](https://johangb.github.io/#proyectos).

### Investigación · Research

[Tesis de pregrado](https://github.com/JohanGB/Proyect-Scotogenic-Model): modelo escotogénico para neutrinos y materia oscura. Flujo en Python que conecta SARAH, SPheno y micrOMEGAs, 13 variables y 22.000 escenarios válidos contrastados con datos experimentales (Universidad de los Andes, 2023–2024).

**Herramientas:** Python (pandas, scikit-learn, LightGBM (evaluado en el experimento), statsmodels) · SQL · Power BI (DAX, Power Query) · Excel avanzado · R · Git

📫 johanesteban2003@gmail.com · [LinkedIn](https://www.linkedin.com/in/johanegb) · 🌐 [johangb.github.io](https://johangb.github.io)

<sub>Desarrollo con IA como asistente de programación; las decisiones, los supuestos y la verificación son míos. · I build with AI as a programming assistant; decisions, assumptions and verification are mine.</sub>
