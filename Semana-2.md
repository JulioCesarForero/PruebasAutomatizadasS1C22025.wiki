## Semana 2 - Recolección y Análisis de Datos

### Descripción General
Durante la segunda semana, nos enfocamos en la recolección y análisis de datos para entender mejor la experiencia de usuario y la calidad percibida de la aplicación bajo prueba.

### Entregables

#### 1. Estrategia de Contacto de Participantes  
Describimos aquí la estrategia utilizada para contactar a los participantes de nuestro estudio:

- **Población objetivo:**  
  Profesionales del sector de Tecnología de la Información (TI) involucrados en procesos de desarrollo y testing, incluyendo QA Engineers, Backend Developers, Product Managers, Technical Leads y otros perfiles técnicos con experiencia en automatización y pruebas de software.

- **Canales de contacto:**  
  Redes sociales, whatsapp, correos electrónicos dirigidos y contactos personales a través de comunidades y foros especializados en TI.

- **Método de selección:**  
  Se aplicó un muestreo intencional y por conveniencia, orientado a garantizar diversidad en roles, años de experiencia y tamaño de empresa. Se buscó alcanzar a un mínimo de 30 participantes, logrando finalmente 51 respuestas representativas del sector en LATAM.

---

#### 2. Formato de Recolección de Información  
- **Método utilizado:**  
  Encuesta en línea.

- **Herramienta:**  
  Microsoft Forms.

- **Enlace a la Encuesta:**  
  [Enlace a la encuesta](https://forms.office.com/Pages/DesignPageV2.aspx?origin=NeoPortalPage&subpage=design&id=fAS9-kj_KkmLu4-YufucysNnl7_TOmtEtMHC1uQKuWBUMEI1Qk9aMUtCSTBTTVdVR1JKNUFGS0RWRy4u)

---

#### 3. Datos Recolectados  
- **Número de participantes:**  
  51 (mínimo 30)

- [Descargar archivo Excel con respuestas](https://github.com/user-attachments/files/19580480/Testing.Strategies.1-51.xlsx)

- [Results Summary about Testing Strategies.pdf](https://github.com/user-attachments/files/19580552/Results.Summary.about.Testing.Strategies.pdf)


---

#### 4. Análisis de Resultados  
- **Video de análisis:**  
  [Estructura del Video](./estructuravideo)

  [[Enlace al video](https://youtu.be/ejemplo)](https://youtu.be/ejemplo)

- **Hipotesis, Desarrollo y Conclusiones**

La encuesta realizada a 51 profesionales del sector TI en LATAM ha permitido recoger datos relevantes sobre las prácticas de testing, la preferencia entre dos estrategias (Testing Pyramid y Testing Ice Cream Cone) y la distribución de pruebas automatizadas versus manuales. Con base en estos datos, se proponen cuatro hipótesis que buscan explicar “qué se está haciendo en el sector” y aportar argumentos para detectar oportunidades de mejora en los procesos de automatización y aseguramiento de la calidad.

---

### Hipótesis 1: El Testing Pyramid es la estrategia preferida y utilizada en el sector TI de LATAM

**Desarrollo:**  
Los datos revelan que, en la pregunta sobre la estrategia utilizada actualmente, 25 de los 51 encuestados indicaron emplear el Testing Pyramid. Además, la familiaridad con esta estrategia es alta, ya que 33 participantes se mostraron más familiarizados con ella, y 40 expresaron que es su opción preferida.  
Esta tendencia sugiere que la metodología del Testing Pyramid, con su énfasis en pruebas unitarias, integración y menor proporción de pruebas de extremo a extremo, es considerada más efectiva para garantizar la calidad del software y reducir costos, lo cual se refleja en la preferencia de quienes trabajan en desarrollo y QA.

**Conclusión:**  
La evidencia cuantitativa confirma que el Testing Pyramid es tanto la estrategia utilizada como la preferida, posicionándola como el estándar en las prácticas de testing dentro del sector TI en LATAM.

---

### Hipótesis 2: Las empresas de mayor tamaño tienden a adoptar una mayor proporción de pruebas automatizadas en comparación con las empresas más pequeñas

**Desarrollo:**  
La encuesta incluyó respuestas de empresas clasificadas como Large y Enterprise, en las cuales se observa mayor inclinación hacia configuraciones de testing con un alto porcentaje de automatización (por ejemplo, 80% automatizadas – 20% manuales). En contraste, existe una parte considerable de respuestas (20 casos) donde se reporta una distribución con mayor peso en las pruebas manuales.  
Aunque no se realizó un cruce directo entre el tamaño de la empresa y la distribución de pruebas, la tendencia sugiere que las organizaciones de mayor escala, por disponer de mayores recursos y especialización, invierten en la automatización para mejorar la eficiencia y acelerar la detección de errores.

**Conclusión:**  
A partir de los datos, se infiere que el acceso a recursos en empresas más grandes favorece la automatización, lo que las posiciona en una dinámica distinta en comparación con las empresas de menor tamaño.

---

### Hipótesis 3: Los perfiles técnicos, especialmente QA Engineers y Backend Developers, muestran mayor afinidad por el Testing Pyramid

**Desarrollo:**  
Entre los roles participantes, QA Engineers y Backend Developers son dos de los perfiles más representados, con 11 y 12 respuestas respectivamente. Estos profesionales, directamente involucrados en la implementación y mantenimiento de pruebas, se inclinan notablemente hacia el Testing Pyramid, una metodología que enfatiza la ejecución de pruebas unitarias – elemento clave en su labor diaria.  
La alta preferencia (40 de 51 encuestados) por el Testing Pyramid respalda la idea de que quienes tienen un perfil técnico valoran la eficiencia, la rapidez y el menor costo asociado a esta estrategia.

**Conclusión:**  
La evidencia respalda que los perfiles técnicos encuentran en el Testing Pyramid una herramienta adecuada para responder a las necesidades de testing, consolidándose como la estrategia dominante entre estos grupos.

---

### Hipótesis 4: Existe una división en la percepción sobre la relación entre la automatización de tests y la calidad del software, evidenciada en un NPS negativo

**Desarrollo:**  
La afirmación “Cuantos más tests automatizados, mejor es la calidad del software” generó respuestas variadas: 12 encuestados se ubicaron como promotores, 19 como pasivos y 20 como detractores, resultando en un NPS de –15.  
Esta dispersión de opiniones indica que, si bien la automatización se asocia con beneficios como la detección temprana de errores y la eficiencia operativa, existe un escepticismo considerable respecto a que un mayor número de tests automatizados garantice de manera directa una calidad superior. Factores como la complejidad de las aplicaciones y la necesidad de pruebas manuales para aspectos de experiencia del usuario contribuyen a esta división.

**Conclusión:**  
El NPS negativo y la diversidad de respuestas demuestran que la relación entre la cantidad de pruebas automatizadas y la calidad del software es un tema controvertido, lo que sugiere la necesidad de un enfoque equilibrado que combine ambos tipos de pruebas.

---

- **Principales hallazgos cuantitativos:**
  - El Testing Pyramid es la estrategia preferida y utilizada por la mayoría de los participantes, evidenciado en las respuestas sobre uso, familiaridad y preferencia.
  - Se observa una distribución heterogénea en la proporción de pruebas automatizadas y manuales, destacándose configuraciones con altos porcentajes de pruebas manuales en algunos casos y mayor automatización en empresas de mayor tamaño.
  - La mayoría de los encuestados son profesionales de Colombia, en su mayoría entre los 26 y 35 años, y con experiencia variada en el sector.

- **Principales hallazgos cualitativos:**
  - Los argumentos a favor del Testing Pyramid se centran en la eficiencia, rapidez en la detección de errores y reducción de costos operativos.
  - Se evidencia una división en la percepción sobre la relación entre el incremento de tests automatizados y la calidad del software, reflejada en un NPS negativo respecto a la afirmación “cuantos más tests automatizados, mejor la calidad del software”.
  
- **Reflexión sobre la estrategia:**
  - La estrategia de contacto fue efectiva para alcanzar a un perfil diverso de profesionales, aunque se identificó la posibilidad de mejorar la tasa de respuesta mediante seguimientos personalizados.
  - Se recomienda ampliar y diversificar los canales de difusión y reforzar el consentimiento informado, para asegurar mayor claridad y participación en futuras investigaciones.

---

#### 5. Reporte Final  
- [Descargar Reporte PDF](./files/Semana2-Reporte.pdf)

---


