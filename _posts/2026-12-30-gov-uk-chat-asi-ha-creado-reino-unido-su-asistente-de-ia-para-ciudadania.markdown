---
layout:        post
title:         "GOV.UK Chat: así ha creado el Reino Unido su asistente de IA para la ciudadanía"
subtitle:      "Tras dos pruebas piloto con más de 10.700 personas usuarias, GOV.UK Chat ya está disponible en su aplicación móvil"
description:   "Cronología de GOV.UK Chat, el asistente de IA del Reino Unido: del prototipo de 2023 a la app móvil, con sus pruebas, datos y decisiones de diseño."
date:          2026-12-30 10:00:00 +0100
author:        "Aunitz Giménez"
header-img:    "img/post-bg-12.jpg"
og-image:      "img/gov-uk-chat-og.jpg"
tags:          [inteligencia artificial, métodos de investigación UX, desarrollo de soluciones digitales]
---

<p>Desde hace muchos años, el <a href="https://gds.blog.gov.uk/" target="_blank" rel="noopener noreferrer">Servicio Digital del Gobierno (Government Digital Service) del Reino Unido</a><sup id="fnref:fn-f1"><a href="#fn:fn-f1" class="footnote">1</a></sup> es todo un referente internacional en el cuidado y la atención que prestan a la experiencia de usuario (UX). Como ejemplo, <a href="https://design-system.service.gov.uk/" target="_blank" rel="noopener noreferrer">su famoso sistema de diseño</a><sup id="fnref:fn-f2"><a href="#fn:fn-f2" class="footnote">2</a></sup> lleva publicado en abierto en GitHub desde el año 2017. No obstante, ya habían empezado a publicar sobre principios y reglas de diseño en 2011.</p>

<p><a href="https://gds.blog.gov.uk/2012/10/16/gov-uk-the-start/" target="_blank" rel="noopener noreferrer">En el año 2012</a> lanzaron el portal <a href="https://www.gov.uk/" target="_blank" rel="noopener noreferrer">GOV.UK</a>, el sitio web unificado de servicios e información del Gobierno. Fue uno de los primeros portales de esta envergadura en adoptar una arquitectura de contenidos centrada en las personas usuarias y en los servicios que ofrece. Hasta entonces, lo habitual era que estos sitios reflejaran la organización interna del Gobierno.</p>

<p>Sus cifras marean. GOV.UK reúne más de 700.000 páginas<sup id="fnref:fn-f3"><a href="#fn:fn-f3" class="footnote">3</a></sup>, de las que unas 80.000 son de orientación al ciudadano<sup id="fnref:fn-f4"><a href="#fn:fn-f4" class="footnote">4</a></sup>. Recibió unos 1.000 millones de visitas en 2025, unos 85 millones al mes, contando solo a quienes aceptan cookies analíticas<sup id="fnref:fn-f5"><a href="#fn:fn-f5" class="footnote">5</a></sup>.</p>

<p>Las personas usuarias pueden encontrar la información y los servicios que necesitan de diversas maneras: algunas utilizan el menú o la página de inicio para navegar por las páginas, otras usan el buscador interno del portal y otras acceden a través de buscadores externos como Google.</p>

<p>Como no podía ser de otro modo, también han sido pioneros en comenzar a experimentar con los usos públicos de la Inteligencia Artificial. Además, son muy generosos con la comunidad publicando periódicamente en su blog información sobre <a href="https://insidegovuk.blog.gov.uk/tag/ai/" target="_blank" rel="noopener noreferrer">sus iniciativas relacionadas con la IA</a> y los resultados de sus experimentos. Gracias a ello he podido resumir sus experiencias en la siguiente cronología.</p>

<h2>Segunda mitad de 2023: prototipo experimental privado</h2>

<p>El 30 de noviembre de 2022 OpenAI abrió ChatGPT al público de forma gratuita. Medio año más tarde el Servicio Digital del Gobierno tiene claro el potencial de esta nueva tecnología para ahorrar tiempo a las personas y hacer que sus interacciones con el Gobierno sean más simples, rápidas y fáciles.</p>

<p>Desarrollaron un primer experimento de chatbot con tecnología de <strong>OpenAI</strong> (ChatGPT). Para ello, <strong>utilizaron una técnica llamada RAG</strong><sup id="fnref:fn-f6"><a href="#fn:fn-f6" class="footnote">6</a></sup>. Un RAG es, muy en resumen, un sistema que permite a un modelo de lenguaje grande (LLM) responder a preguntas sobre un corpus de conocimiento propio y actualizado que no ha formado parte de su entrenamiento previo. Dicho de otro modo, gracias al RAG, el chatbot podía responder a preguntas sobre el contenido del portal GOV.UK.</p>

<p>El objetivo principal del chatbot fue facilitar a las personas usuarias la búsqueda de respuestas a sus preguntas entre los <strong>cientos de miles de páginas</strong> de GOV.UK.</p>

<p>El experimento tuvo cinco fases de un par de semanas cada una: tres internas, una con una docena de personas y un <strong>piloto privado con 1.000 invitados</strong>.</p>

<p>Una de las fases internas incluyó un ejercicio de "equipo rojo", donde personal del Gobierno trató de vulnerar el sistema o conseguir que no funcionara como estaba previsto.</p>

<p>De esta forma, pudieron seguir iterando y mejorando el sistema, observar su respuesta y recopilar datos para <strong>ganar en confianza en la evaluación de esta nueva tecnología</strong>.</p>

<figure>
    <img src="{{ site.baseurl }}/img/gov-uk-chat-01.webp" loading="lazy" alt="Tres puntos indican que GOV.UK Chat está preparando una respuesta sobre el cobro del IVA al vender servicios en línea a clientes de Italia" width="750" height="546" class="center-block">
    <figcaption>Primer prototipo experimental de GOV.UK Chat. Imagen: <a href="https://insidegovuk.blog.gov.uk/2024/01/18/the-findings-of-our-first-generative-ai-experiment-gov-uk-chat/" target="_blank" rel="noopener noreferrer">GDS, 18 ene 2024</a>, OGL v3.0</figcaption>
</figure>

<p>Los resultados de esta primera experiencia no fueron del todo positivos. Concluyeron que, en general, <strong>las respuestas no alcanzaron el nivel de precisión exigido</strong> para un sitio como GOV.UK, donde la exactitud de los datos es crucial. Asimismo, observaron <strong>algunos casos de <a href="{% post_url 2026-07-11-la-ia-dejara-casi-de-inventarse-informacion %}">alucinaciones</a></strong>.</p>

<p>En mi opinión, probaron la tecnología en un <strong>momento demasiado incipiente</strong> de la misma como para obtener resultados plenamente satisfactorios. <strong>En Adimedia hemos desarrollado un asistente de IA basado en RAG</strong> que funciona realmente bien y que está diseñado para responder solo a partir de contenido real. Eso sí, estamos en 2026 y los modelos más avanzados de hoy no tienen nada que ver con los de mediados de 2023.</p>

<p>En este sentido es interesante que a través de las preguntas que les hacen en el blog aportan información de detalle técnico. El modelo que usaron para generar las respuestas fue el <strong>GPT-3.5-turbo-16k</strong> de OpenAI consumido vía API. Esto confirma mi sospecha de que el causante principal de las alucinaciones era la inmadurez del modelo utilizado.</p>

<p>Otro dato técnico interesante que aportaron es que para facilitar el desarrollo utilizaron LangChain, un framework de trabajo con IA que era muy popular en aquel momento.</p>

<h2>Finales de 2024: prueba piloto en la web</h2>

<p>El equipo de GOV.UK continuó trabajando en mejorar la precisión de las respuestas. <a href="https://insidegovuk.blog.gov.uk/2024/11/05/were-running-a-private-beta-of-gov-uk-chat/" target="_blank" rel="noopener noreferrer">En noviembre de 2024</a> afirman que nadie en la industria ha logrado una precisión de 100% al generar respuestas y que gestionar el riesgo de alucinaciones forma parte del trabajo con esta tecnología.</p>

<p>Recopilan las medidas que habían aplicado hasta ese momento para reducir el riesgo de respuestas inexactas:</p>

<ul>
    <li>Evaluar la precisión de las respuestas del LLM a medida que iteraban.</li>
    <li>Evaluar las respuestas de la IA comparándolas con ejemplos de respuestas escritas por especialistas en contenidos digitales.</li>
    <li>Supervisar las respuestas inexactas o inapropiadas e investigar cuándo ocurren.</li>
    <li>Explicar a las personas usuarias el riesgo de recibir respuestas inexactas como parte del proceso de bienvenida al chatbot.</li>
    <li>Proporcionar un enlace debajo de cada respuesta para que las personas usuarias puedan consultar las páginas de GOV.UK de las que procede la información.</li>
</ul>

<p>También probaron la seguridad del sistema realizando simulacros de ataque.</p>

<p>Esta prueba piloto se hizo mostrando un enlace para probar GOV.UK Chat en ciertas páginas seleccionadas del portal GOV.UK. El objetivo era recopilar datos sobre cómo se utilizaba el chatbot en situaciones reales. La duración aproximada de la prueba piloto fue de 4 semanas.</p>

<figure>
    <img src="{{ site.baseurl }}/img/gov-uk-chat-02.webp" loading="lazy" alt="En el móvil, GOV.UK Chat se presenta como una herramienta experimental de IA para consultas sobre empresas y comercio" width="750" height="421" class="center-block">
    <figcaption>Saludo inicial del piloto web, limitado a empresa y comercio. Imagen: <a href="https://insidegovuk.blog.gov.uk/2024/11/05/gov-uk-chat-understanding-and-addressing-jailbreaking-in-our-generative-ai-experiment/" target="_blank" rel="noopener noreferrer">GDS, 5 nov 2024</a>, OGL v3.0</figcaption>
</figure>

<p><a href="https://insidegovuk.blog.gov.uk/2026/03/16/5-things-we-learned-testing-gov-uk-chat-an-ai-assistant-for-government/" target="_blank" rel="noopener noreferrer">En un post reciente</a> cuentan que para esta prueba reclutaron a <strong>10.136 personas</strong> que formularon <strong>23.838 preguntas</strong> en la versión web de GOV.UK Chat.</p>

<p>Para construir el chatbot mantuvieron la técnica llamada Generación Aumentada por Recuperación (RAG, por sus siglas en inglés). Los modelos utilizados para generar las respuestas fueron <strong>GPT-4o</strong> y <strong>GPT-4o mini</strong> de OpenAI.</p>

<h3>Decisiones de diseño sobre GOV.UK Chat</h3>

<p>Uno de los aspectos que más me interesan como especialista en experiencia de usuario son las <strong>decisiones de diseño</strong> que tomó el equipo responsable de la prueba piloto de GOV.UK Chat.</p>

<p>El mayor reto fue <strong>comunicar el carácter experimental</strong> del chatbot de IA <strong>sin comprometer la reputación de la marca</strong> GOV.UK. El proceso de diseño les llevó varios meses y realizaron múltiples rondas de pruebas de usuario.</p>

<figure>
    <img src="{{ site.baseurl }}/img/gov-uk-chat-03.webp" loading="lazy" alt="La página de registro y la conversación en el móvil, junto a la respuesta en escritorio con enlaces para comprobarla y opciones para valorar su utilidad" width="750" height="422" class="center-block">
    <figcaption>Versiones móvil y de escritorio del piloto web. Imagen: <a href="https://insidegovuk.blog.gov.uk/2024/11/28/how-were-designing-gov-uk-chat/" target="_blank" rel="noopener noreferrer">GDS, 28 nov 2024</a>, OGL v3.0</figcaption>
</figure>

<p>Algunas de las conclusiones a las que llegaron fueron las siguientes:</p>

<ul>
    <li>El logotipo de la corona de GOV.UK transmitía a las personas usuarias que la herramienta era fiable.</li>
    <li>Las cajas hicieron que la experiencia se pareciera más a un chat y atrajeron la atención de las personas usuarias hacia las respuestas.</li>
    <li>Las personas usuarias manifestaron que el color amarillo hacía que GOV.UK Chat pareciera más amigable.</li>
</ul>

<p>También experimentaron con muchos avatares diferentes. Un detalle interesante es que quisieron <strong>evitar las referencias visuales a la magia y los robots</strong>, que pudiesen dificultar a las personas usuarias comprender cómo funciona esta tecnología, y en su lugar exploraron la posibilidad de darle a la tecnología una apariencia amigable y explicar con mucha claridad su funcionamiento.</p>

<h4>Funcionalidad de comprobación de las respuestas</h4>

<p>La tecnología de aquel momento no estaba exenta del riesgo de generar respuestas inexactas. Por eso, dieron una importancia clave a que las personas usuarias pudieran comprobar su veracidad en las páginas de GOV.UK de las que procedía la información. Esta funcionalidad tiene otra ventaja: ayuda a las personas a continuar su navegación en el portal.</p>

<figure>
    <a href="{{ site.baseurl }}/img/gov-uk-chat-04-xl.webp" target="_blank" rel="noopener noreferrer"><img src="{{ site.baseurl }}/img/gov-uk-chat-04.webp" loading="lazy" alt="Variantes para verificar una respuesta en GOV.UK mediante enlaces en el texto, listas desplegables o tarjetas con flechas" width="750" height="421" class="center-block"></a>
    <figcaption>Pruebas de diseño para comprobar las respuestas. Imagen: <a href="https://insidegovuk.blog.gov.uk/2024/11/28/how-were-designing-gov-uk-chat/" target="_blank" rel="noopener noreferrer">GDS, 28 nov 2024</a>, OGL v3.0</figcaption>
</figure>

<h4>Gestionar la confianza y las expectativas</h4>

<p>Debido al riesgo de alucinaciones, desde el equipo de diseño, quisieron ayudar a las personas usuarias a depositar el nivel adecuado de confianza en el producto. Inicialmente probaron dos maneras que no les funcionaron:</p>

<ul>
    <li>Contenido específico de advertencia en la página de inicio.</li>
    <li>Una página dedicada a “antes de empezar”.</li>
</ul>

<p>Después de realizar varias rondas de pruebas e iteraciones, la solución elegida fue una serie de mensajes de advertencia que el chatbot lanza cuando la persona usuaria accede por primera vez a la herramienta.</p>

<figure>
    <img src="{{ site.baseurl }}/img/gov-uk-chat-05.webp" loading="lazy" alt="El saludo de GOV.UK Chat termina con un aviso en negrita sobre las limitaciones de la herramienta" width="750" height="396" class="center-block">
    <figcaption>Aviso de limitaciones en la bienvenida. Imagen: <a href="https://insidegovuk.blog.gov.uk/2024/11/28/how-were-designing-gov-uk-chat/" target="_blank" rel="noopener noreferrer">GDS, 28 nov 2024</a>, OGL v3.0</figcaption>
</figure>

<p>Las pruebas con personas usuarias revelaron que existían algunos malentendidos sobre <a href="{% post_url 2026-02-21-como-funciona-la-inteligencia-artificial-generativa %}">cómo funciona la IA generativa</a>. Por ejemplo, algunas personas creían que:</p>

<ul>
    <li>La única causa posible de una respuesta inexacta era haber formulado mal la pregunta.</li>
    <li>Las respuestas no podían ser inexactas, ya que la información provenía de GOV.UK.</li>
    <li>Si hubiera alguna inexactitud, podrían detectarla.</li>
</ul>

<p>Para abordar este problema, adoptaron un enfoque educativo para <strong>explicar los riesgos de la IA generativa</strong>. Aprovechan el proceso de bienvenida a la herramienta para aclarar qué es una alucinación y otros conceptos. Es una lástima que no aporten capturas de los mensajes en los que explican estos conceptos, porque tengo verdadera curiosidad por ver cómo lo hicieron.</p>

<h3>Conclusión de la prueba piloto en la web y próximos pasos</h3>

<p>Las pruebas con personas usuarias les demostraron que, a pesar de las dificultades, GOV.UK Chat tenía el <strong>potencial de ayudar</strong> a reducir la complejidad de la navegación y a resumir información compleja en GOV.UK.</p>

<p>Conscientes de que la IA es una tecnología que avanza rápidamente, <strong>manifestaron su voluntad de seguir explorando</strong> nuevas opciones y patrones de diseño.</p>

<h2>Otoño de 2025: prueba piloto en la aplicación móvil</h2>

<p>En julio de 2025 el GDS lanzó la primera versión de la beta pública de la <strong>aplicación móvil de GOV.UK</strong>. Un nuevo canal para GOV.UK y un hito histórico para el GDS.</p>

<figure>
    <img src="{{ site.baseurl }}/img/gov-uk-chat-06.webp" loading="lazy" alt="Tres pantallas de la aplicación de GOV.UK en fase beta muestran el listado de temas, la bienvenida y las sugerencias de búsqueda al escribir «pay tax»" width="750" height="469" class="center-block">
    <figcaption>La app de GOV.UK en beta pública. Imagen: <a href="https://gds.blog.gov.uk/2025/12/01/insights-from-the-first-five-months-of-the-gov-uk-app-public-beta/" target="_blank" rel="noopener noreferrer">GDS, 1 dic 2025</a>, OGL v3.0</figcaption>
</figure>

<p>A principios de octubre de 2025, la aplicación ya contaba con 140.000 descargas. Esa cifra aumentó a casi 260.000 el 24 de noviembre.</p>

<p>En otoño de 2025 utilizaron el sistema TestFlight de iOS para dar acceso a <strong>641 personas</strong> a una versión de la aplicación con GOV.UK Chat integrado; estas personas formularon <strong>2.670 preguntas</strong> en 4 semanas.</p>

<h2>Marzo de 2026: momento de extraer conclusiones</h2>

<p>Durante las dos pruebas piloto de GOV.UK Chat, más de <strong>10.700 personas</strong> formularon unas <strong>26.500 preguntas</strong> sobre servicios gubernamentales, desde impuestos y prestaciones hasta visados. El equipo del GDS evaluó la precisión, la fiabilidad, la velocidad, la seguridad y la confianza de las personas usuarias.</p>

<p>El GDS ha declarado que estos proyectos piloto representaron uno de los mayores estudios de campo con personas usuarias que han realizado jamás y <strong>la mayor prueba pública de IA generativa del Gobierno del Reino Unido</strong>.</p>

<p>Como en anteriores ocasiones, el GDS con enorme generosidad <a href="https://insidegovuk.blog.gov.uk/2026/03/16/5-things-we-learned-testing-gov-uk-chat-an-ai-assistant-for-government/" target="_blank" rel="noopener noreferrer">publicó en marzo un post</a> en el blog de GOV.UK con las 5 conclusiones principales de los proyectos piloto. Vamos a repasarlas.</p>

<figure>
    <a href="{{ site.baseurl }}/img/gov-uk-chat-07-xl.webp" target="_blank" rel="noopener noreferrer"><img src="{{ site.baseurl }}/img/gov-uk-chat-07.webp" loading="lazy" alt="GOV.UK Chat explica cómo solicitar una plaza de guardería gratuita, advierte de que puede equivocarse y enlaza las tres páginas consultadas" width="750" height="500" class="center-block"></a>
    <figcaption>Respuesta sobre guardería gratuita, con las páginas consultadas. Imagen: <a href="https://insidegovuk.blog.gov.uk/2026/03/16/5-things-we-learned-testing-gov-uk-chat-an-ai-assistant-for-government/" target="_blank" rel="noopener noreferrer">GDS, 16 mar 2026</a>, OGL v3.0</figcaption>
</figure>

<h3>1. GOV.UK Chat ofrece a las personas usuarias una forma más rápida de obtener respuestas</h3>

<p>Las personas usuarias les comentaron que <strong>GOV.UK Chat les ahorra tiempo</strong>. Quienes participaron indicaron que las respuestas de GOV.UK Chat les ayudaron a decidir qué hacer a continuación, proporcionando respuestas claras y concisas, enlaces relevantes y listas paso a paso; en algunos casos, incluso les ahorró una llamada al centro de atención telefónica del departamento correspondiente.</p>

<h3>2. Han logrado grandes avances en el aumento de la precisión y la calidad de las respuestas</h3>

<p>Gracias al trabajo de sus técnicos y a los avances en los modelos de IA subyacentes, han podido aumentar los índices de precisión de las respuestas del 76% de su primera medición, cuya fecha no indican, a la cifra actual del <strong>90% de precisión</strong> en todos los temas. Es un criterio estricto: si una respuesta solo cubre parte de la pregunta, la cuentan como imprecisa.</p>

<p>Explican que evalúan las respuestas mediante una combinación de expertos en la materia y herramientas de evaluación automatizadas.</p>

<p>Quieren ser transparentes con las personas usuarias y por eso advierten que, <strong>al igual que todos los asistentes de IA, GOV.UK Chat puede cometer errores</strong>. Han comprobado que a las personas usuarias no les sorprende recibir este tipo de advertencias, ya que son comunes en el sector. La investigación también demostró que las personas usuarias valoran positivamente la funcionalidad de comprobación de las respuestas.</p>

<h3>3. Confían en las medidas de seguridad implementadas y en el rendimiento del sistema desplegado a gran escala</h3>

<p>Durante los dos programas piloto, se registraron <strong>508 intentos de piratear GOV.UK Chat</strong>. Estos intentos buscaban engañar al sistema para que proporcionase una respuesta inapropiada o perjudicial. Todos los intentos de pirateo fueron atajados.</p>

<p>A nivel de rendimiento y escalabilidad afirman que el sistema soporta la demanda sin problemas. Declaran que actualmente utilizan la <strong>plataforma Bedrock de Amazon</strong> y los modelos <strong>Claude de Anthropic</strong> para la última versión de GOV.UK Chat.</p>

<p>Destacan como importante que el sistema está preparado para poder cambiar de modelo de IA con facilidad.</p>

<h3>4. Están mejorando la forma en que gestionan la respuesta del asistente cuando no puede contestar</h3>

<p>Distinguen tres situaciones:</p>

<ol>
    <li><strong>Preguntas fuera de alcance.</strong> GOV.UK Chat solo responde a partir de las guías oficiales del Gobierno británico. Es una decisión de diseño, así que siempre habrá preguntas que se queden sin respuesta.</li>
    <li><strong>Preguntas ambiguas.</strong> En el piloto web, algunas consultas sí entraban en su ámbito, pero estaban formuladas de tal manera que el sistema no podía contestar con suficiente confianza y, a veces, no daba respuesta. Para corregirlo, ahora el chat puede <strong>pedir aclaraciones a la persona usuaria</strong>.</li>
    <li><strong>Casos personales.</strong> Algunas personas querían hablar con un asesor que pudiera consultar sus datos, algo que el servicio no permite hoy. A largo plazo, trabajan para <strong>derivarlas al equipo de atención del departamento adecuado</strong> sin salir de la misma interfaz del chat.</li>
</ol>

<h3>5. Las personas usuarias quieren respuestas más rápidas</h3>

<p>Al diseñar sistemas como GOV.UK Chat con modelos LLM, actualmente existe un <strong>equilibrio entre velocidad y precisión</strong>.</p>

<p>Para el GDS la precisión es lo más importante y es lo que priorizan. Por eso, las respuestas de GOV.UK Chat son más lentas de lo que les gustaría: un promedio de <strong>10,7 segundos por respuesta</strong>. Consideran que es un tiempo aceptable, pero en las pruebas detectaron que la satisfacción de las personas usuarias aumentaba si aumentaba la velocidad de la respuesta.</p>

<p>A futuro, quieren ganar velocidad sin perder calidad. Una opción que estudian es el <em>streaming</em> de respuestas, es decir, que el texto empiece a aparecer antes de estar completo, como en ChatGPT o Claude. Gustó en las pruebas, pero obliga a rediseñar parte de los filtros de seguridad, y eso les supone bastante trabajo.</p>

<h3>Detalles metodológicos de la investigación</h3>

<p>Como especialista en investigación en UX no me resisto a resumir (y envidiar 😅) los métodos de investigación que utilizaron durante las dos pruebas piloto.</p>

<p>Recordemos que para la prueba piloto sobre la versión web de GOV.UK Chat realizada a finales de 2024 reclutaron a 10.136 personas que formularon 23.838 preguntas. Para la prueba piloto sobre el chat integrado en la aplicación móvil que se realizó en otoño de 2025 dieron acceso a 641 personas que formularon 2.670.</p>

<p>Para el proyecto piloto web, utilizaron 6 métodos:</p>

<ol>
    <li>Evaluación comparativa basada en tareas: realizaron 99 <a href="{% post_url 2023-05-04-que-es-un-test-de-usabilidad-con-personas-usuarias %}">pruebas de usabilidad remotas</a> durante las cuales a cada participante se le dieron 5 tareas para completar.</li>
    <li>Estudio mediante diario: pidieron a 15 personas que llevaran un diario de su uso del chat durante una semana y completaron 30 horas de entrevistas y observaciones en vídeo.</li>
    <li>Encuesta: analizaron 576 encuestas y revisaron las 2.135 preguntas que formularon las personas encuestadas.</li>
    <li>Evaluación manual: revisaron y puntuaron 419 conversaciones y 1.084 pares de preguntas y respuestas.</li>
    <li>Análisis de rendimiento: analizaron las rutas de 4.764 recorridos de usuario.</li>
    <li>Análisis de conversaciones: realizaron un análisis cualitativo detallado de 29 conversaciones.</li>
</ol>

<p>En el estudio de la aplicación, se centraron en las áreas donde habían realizado cambios significativos entre los programas piloto:</p>

<ol>
    <li>Análisis de rendimiento: analizaron el uso que hicieron 641 personas de GOV.UK Chat en la aplicación.</li>
    <li>Análisis de la calidad de las respuestas: revisaron las respuestas de 1.338 preguntas incluidas en el alcance del estudio.</li>
    <li>Estudio de velocidad de respuesta: invitaron a 144 participantes a dar su opinión sobre las respuestas a 4 velocidades diferentes y 3 modos de respuesta diferentes.</li>
    <li>Estudio de observación de usuarios: realizaron observaciones con 12 participantes de 3 segmentos diferentes.</li>
    <li>Análisis de la encuesta: analizaron 45 respuestas de la encuesta en función de 3 métricas clave: motivación de la persona usuaria, utilidad percibida y satisfacción general.</li>
</ol>

<h2>Primavera de 2026: disponible en abierto en la aplicación móvil</h2>

<p>El 26 de marzo de 2026 se activó para quienes usan la app de GOV.UK, pero el GDS no lo promocionó, porque antes quería observar su uso en condiciones reales.</p>

<p>El <a href="https://gds.blog.gov.uk/2026/05/14/gov-uk-chat-launches/" target="_blank" rel="noopener noreferrer">anuncio público llegó el 14 de mayo de 2026</a>. Para entonces, ya lo habían usado más de 7.800 personas, con más de 15.000 preguntas.</p>

<figure>
    <img src="{{ site.baseurl }}/img/gov-uk-chat-08.webp" loading="lazy" alt="Junto al mensaje de bienvenida en el móvil, GOV.UK Chat anuncia respuestas en segundos las 24 horas del día, los 7 días de la semana" width="750" height="498" class="center-block">
    <figcaption>Lanzamiento de GOV.UK Chat en la app. Imagen: <a href="https://www.gov.uk/government/news/millions-to-get-faster-easier-access-to-government-support-with-new-ai-tool" target="_blank" rel="noopener noreferrer">DSIT, 14 may 2026</a>, OGL v3.0</figcaption>
</figure>

<p>En el post del anuncio consideran que esta nueva herramienta es el cambio más importante en la forma en que las personas interactúan con el contenido gubernamental desde el lanzamiento del sitio web GOV.UK en 2012.</p>

<p>Es interesante conocer algunos ejemplos que aportan sobre cuáles son los temas sobre los que preguntan las personas usuarias. La mayor demanda se concentra en tres temas:</p>

<ul>
    <li>Impuestos</li>
    <li>Conducción y transporte</li>
    <li>Prestaciones sociales</li>
</ul>

<p>Además, durante las pruebas previas, GOV.UK Chat resultó especialmente útil en situaciones cotidianas pero complejas:</p>

<ul>
    <li>Crianza: ser madre o padre por primera vez y entender las ayudas para el cuidado infantil.</li>
    <li>Vivienda: comprar la primera casa.</li>
    <li>Trabajo y fiscalidad: explorar programas de aprendizaje o entender el impuesto sobre la renta.</li>
    <li>Jubilación: planificarla y entender la pensión estatal.</li>
</ul>

<p>En un <a href="https://insidegovuk.blog.gov.uk/2026/08/19/designing-gov-uk-chat-for-the-gov-uk-app/" target="_blank" rel="noopener noreferrer">post de agosto de 2026</a> explican cómo el equipo de diseño tuvo que realizar algunas adaptaciones específicas para el entorno móvil. Es muy interesante la animación que incluyo aquí, en la que se ve cómo explican a las personas usuarias <a href="{% post_url 2026-05-12-buenas-practicas-usabilidad-chatbot-ia-sitio-web %}">qué esperar del chatbot</a>. Basándose en pruebas y opiniones de las personas usuarias, lo materializaron en 3 pantallas del proceso de bienvenida del chat.</p>

<figure>
    <video src="{{ site.baseurl }}/img/gov-uk-chat-09.webm" width="750" height="768" autoplay loop muted playsinline controls title="La bienvenida de GOV.UK Chat en la aplicación móvil explica cómo comprobar las respuestas y pide aceptar el uso de los datos de la conversación" class="center-block"></video>
    <figcaption>Proceso de bienvenida al chat en la app. Animación: <a href="https://insidegovuk.blog.gov.uk/2026/08/19/designing-gov-uk-chat-for-the-gov-uk-app/" target="_blank" rel="noopener noreferrer">GDS, 19 ago 2026</a>, OGL v3.0</figcaption>
</figure>

<p>Se han centrado en tres mensajes, uno por pantalla:</p>

<ol>
    <li>El propósito y el alcance de GOV.UK Chat.</li>
    <li>Recordar a las personas que la IA puede cometer errores y animarlas a verificar las respuestas a través de las fuentes proporcionadas.</li>
    <li>Solicitar el consentimiento a la persona usuaria explicando cómo se utilizan los datos de la conversación.</li>
</ol>

<h2>Planes de futuro del GDS</h2>

<p>El GDS prevé <strong>llevar GOV.UK Chat a la web</strong>, pero no ha publicado una fecha. Lo contaba en <a href="https://insidegovuk.blog.gov.uk/2025/12/16/gov-uk-has-entered-the-chat-our-vision-for-gov-uk-chat/" target="_blank" rel="noopener noreferrer">un post de diciembre de 2025</a>, en el que también explicaba tres líneas de trabajo que está explorando:</p>

<ol>
    <li><strong>Hacer trámites desde el chat.</strong> Estudian cómo ofrecer gestiones sencillas con la Administración dentro de la propia conversación. Se inspiran en Diia.AI, de Ucrania.</li>
    <li><strong>Derivar a la atención adecuada.</strong> Cuando haga falta, el chat pasaría a la persona usuaria al equipo o al servicio digital del departamento que pueda resolver su consulta.</li>
    <li><strong>Integrarlo en los servicios de los departamentos.</strong> Quieren ver cómo implantar el chat en servicios que ya existen y qué valor aportaría ahí.</li>
</ol>

<h2>Conclusión</h2>

<p>En menos de tres años, GOV.UK Chat ha pasado de ser un prototipo para 1.000 invitados a estar disponible en la aplicación móvil. Muy generosamente y durante el camino, el GDS ha publicado qué funcionó, qué no y cómo lo midió.</p>

<p>Me quedo con que han llegado a la conclusión de que <strong>la IA ayuda a las personas usuarias a consultar el contenido de GOV.UK</strong> y con que es un nuevo canal de consulta que ha llegado para quedarse.</p>

<p>Estoy muy interesado en probarlo, pero la aplicación móvil de GOV.UK no se puede instalar en móviles españoles. Buscaré la manera de acceder a la app y <strong>publicaré un próximo post con una <a href="{{ site.baseurl }}{% post_url 2023-05-08-que-es-un-test-heuristico %}">prueba heurística</a> a fondo</strong>.</p>

<hr>

<p><strong>Créditos de las imágenes.</strong> © Crown copyright. Contains public sector information licensed under the <a href="https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/" target="_blank" rel="noopener noreferrer">Open Government Licence v3.0</a>. GDS: Government Digital Service. DSIT: Department for Science, Innovation and Technology. Este artículo no está avalado por el Gobierno del Reino Unido.</p>

<hr>

<div class="footnotes">
    <ol>
        <li id="fn:fn-f1">
            <p>Unidad del Gobierno británico que dirige la transformación digital de los servicios públicos y gestiona el portal GOV.UK.&nbsp;<a href="#fnref:fn-f1" class="reversefootnote">&#8617;</a></p>
        </li>
        <li id="fn:fn-f2">
            <p><a href="{{ site.baseurl }}{% post_url 2019-12-26-que-es-un-design-system %}">Qué es un sistema de diseño</a>.&nbsp;<a href="#fnref:fn-f2" class="reversefootnote">&#8617;</a></p>
        </li>
        <li id="fn:fn-f3">
            <p>Incluye noticias, publicaciones, estadísticas y otros contenidos. Fuente: <a href="https://insidegovuk.blog.gov.uk/2024/11/05/were-running-a-private-beta-of-gov-uk-chat/" target="_blank" rel="noopener noreferrer">Inside GOV.UK, noviembre de 2024</a>.&nbsp;<a href="#fnref:fn-f3" class="reversefootnote">&#8617;</a></p>
        </li>
        <li id="fn:fn-f4">
            <p>Cómo hacer un trámite, qué derechos u obligaciones tienes o cómo cumplir una norma. Fuente: <a href="https://gds.blog.gov.uk/2026/05/14/gov-uk-chat-launches/" target="_blank" rel="noopener noreferrer">Government Digital Service, mayo de 2026</a>.&nbsp;<a href="#fnref:fn-f4" class="reversefootnote">&#8617;</a></p>
        </li>
        <li id="fn:fn-f5">
            <p><a href="https://insidegovuk.blog.gov.uk/2026/01/28/how-people-used-gov-uk-in-2025/" target="_blank" rel="noopener noreferrer">Datos oficiales del GDS</a>, publicados en enero de 2026.&nbsp;<a href="#fnref:fn-f5" class="reversefootnote">&#8617;</a></p>
        </li>
        <li id="fn:fn-f6">
            <p><a href="https://es.wikipedia.org/wiki/Generaci%C3%B3n_aumentada_por_recuperaci%C3%B3n" target="_blank" rel="noopener noreferrer">Qué es un RAG</a>.&nbsp;<a href="#fnref:fn-f6" class="reversefootnote">&#8617;</a></p>
        </li>
    </ol>
</div>
