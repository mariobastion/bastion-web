# CLAUDE.md — Web de Bastión Defensa

Contexto para trabajar en la landing de bastiondefensa.com (proyecto Astro). Léelo entero antes de tocar nada.

> **Última actualización: 29/11/2026.** Refleja la web tal como está: una sola sección `#como-trabajo` con la escalera Revisión externa → Análisis completo → Vigilancia continua (pestañas con panel), la revisión como puerta de entrada (hero, menú, botón flotante y CTA final), sin plazos de aviso ni llamada de 10 minutos, y **una web que habla al gerente de asesorías y gestorías** (rondas 12 y 14, con una sección de datos con fuentes, `#datos`). Las rondas 1 a 14 de la sección 9 están aplicadas (las rondas 2 a 9 hablan de "chequeo", "`#revision`", "`#chequeo`" y "`#vigilancia`": son historia, esos nombres y secciones ya no existen).

---

## 1. Cómo trabajar conmigo

- Soy Mario, fundador y único trabajador de Bastión Defensa. Perfil técnico (ciberseguridad), pero **no quiero tocar HTML ni CSS**: tú haces los cambios directamente en el código.
- Después de cada cambio, explícame en español llano, en 1-3 líneas por cambio, qué has hecho y dónde se ve en la página. No me vuelques el código.
- Antes de dar algo por terminado, ejecuta el build (`npm run build`) y confirma que no hay errores. Si levantas el servidor de desarrollo, dame la URL para revisarlo.
  - **Nota técnica del entorno:** en esta máquina hay un proceso `astro dev --host` corriendo como root desde antes de estas sesiones (no lo lancé yo, no tengo sudo para pararlo). Regenera `node_modules/.vite` y `.astro` con permisos de root, así que `npm run build` como usuario normal suele fallar con `EACCES`. Mientras ese proceso siga vivo, valida los cambios contra `http://127.0.0.1:4321` (ya sirve la versión en caliente) en vez de insistir con el build formal. *(08/10: ese proceso root ya no estaba activo.)* **No levantes tú el servidor de desarrollo, ni directamente ni sirviendo una copia del proyecto: lo arranco yo.** Valida contra el que tengo yo abierto (normalmente `http://127.0.0.1:4321`; si el puerto estaba ocupado, Astro usa el 4322 o el siguiente). Si no responde en ningún puerto, dímelo y espera a que lo arranque, en vez de montar uno por tu cuenta. (Nota: `.astro/` sigue siendo de root, así que `astro dev` lanzado por un usuario normal puede fallar con `EACCES`; se arregla con `sudo chown -R mario:mario .astro`.)
- No hagas commit, push ni despliegues sin que te lo pida. **Los commits y los pushes los hago yo a mano: no los cuentes como pendientes.**
- Las decisiones de negocio (precios, permanencia, tiempos de respuesta, qué promete el servicio) son mías. Si un cambio depende de una de ellas, pregúntame antes. **Nunca inventes datos.**
- Cuando cierres una tarea o yo tome una decisión de la lista de pendientes (sección 8), actualiza este archivo: marca la tarea como hecha y mueve la decisión a "Decidido". Así el contexto no se queda viejo.
- **Después de cada cambio, revisa toda la página** (textos, botones, enlaces, colores, metadatos, JSON-LD, FAQ y comentarios TODO) **y dime qué deja de cuadrar con el cambio. No lo arregles sin preguntarme.**
- **Nunca escribas en este archivo tarifas internas** (precio por equipo adicional, número máximo de clientes). Solo lo que se publica.

---

## 2. El negocio en 30 segundos

- **Servicio:** vigilancia de los servidores locales y equipos de trabajo de PYMEs con herramientas de código abierto (Wazuh detecta, TheHive gestiona las alertas).
- **Ángulo principal:** el punto ciego del fin de semana. Intrusiones silenciosas que avanzan cuando nadie mira, antes de llegar a las copias de seguridad.
- **Cliente:** gerente o socio de una asesoría, gestoría o despacho de abogados de 5 a 20 personas. No técnico y muy ocupado; le preocupan los plazos de sus clientes y los datos que le confían.
- **La web se nombra para "asesorías y gestorías"** (rondas 12 y 14), sin decir nunca "solo para...": cualquier PYME con servidor propio puede contratar. El nicho solo se nombra en la insignia del hero, los metadatos, el pie y el título de `#datos`; en el resto se le habla de "tú". El titular del hero ("Tu oficina tiene alarma. / ¿Y tu servidor?") no dice para quién es. El enfoque de otros nichos (logística...) lo trabajo yo en llamadas.
- **Canal:** llamo por teléfono y la web tiene que confirmar que esto es serio y permitir dar el siguiente paso en el momento. El tráfico frío es secundario.

### Oferta en escalera

La web muestra toda la escalera con precios (revisión externa, análisis completo y vigilancia continua) en la sección `#como-trabajo`, pero **solo invita a la revisión como primer paso**. Las condiciones que se pactan en las llamadas (precios especiales, pago fraccionado, revisiones sin coste) **nunca van en la web**.

**Nombres (decididos en la ronda 11):** "Revisión externa", "Análisis completo" (masculino: "el análisis completo"; sustituye a "Chequeo de 14 días") y "Vigilancia continua" (sustituye a "vigilancia mensual" y "servicio mensual"). **El análisis completo incluye la revisión externa.** La revisión externa y el análisis completo son de **pago único**. **El informe de la revisión externa se entrega en 2 días** y lo explico en 15 minutos. En la escalera el IVA se indica una sola vez ("Precios sin IVA.", nota bajo la frase de la cabecera); en el resto de la web los precios siguen con "+ IVA".

Qué botón lleva cada panel: revisión externa → "Pide tu revisión externa" (cal.com/revision-externa); análisis completo → "Pide tu análisis completo" (cal.com/analisis-completo); vigilancia continua → "Pide tu análisis completo" (cal.com/analisis-completo), porque la vigilancia siempre empieza por el análisis.

1. **Revisión externa** — primer escalón, **49 € + IVA**, **sin instalar nada** (en la web se dice "No toco nada tuyo: lo reviso todo desde fuera"): qué puertas tiene abiertas en internet el cliente (correo, dominio y web). Entrego un informe de una página y lo explico en una llamada de 15 minutos. **Se descuenta del análisis completo** si después lo hace. Se reserva en **https://cal.com/mariobastion/revision-externa**; la reserva **no lleva pago**: en una primera llamada pido los datos (dominio, un correo y, si quieren, la IP pública) y después entrego el informe y lo explico.
2. **Análisis completo** (14 días de sonda; antes "Chequeo de 14 días") — incluye la revisión externa; producto de entrada al servicio, de pago, **390 € + IVA**, **gratis si contrata la vigilancia en los 30 días siguientes**. **Segundo escalón; la web solo invita a él desde su panel y el de la vigilancia continua en `#como-trabajo`.** Se pide reservando en **https://cal.com/mariobastion/analisis-completo**; el correo (info@bastiondefensa.com) queda como alternativa para quien prefiera escribir. Incluye:
   - La instalación de la sonda, que hace **el informático del cliente guiado por mí**. La sonda solo observa: no cambia nada ni afecta a la operativa. (Si el cliente no tiene informático, la instalo yo con su autorización por escrito; es la única excepción a "no toco nada".)
   - 14 días de vigilancia.
   - Un informe en lenguaje llano: resumen de una página con los números clave y un semáforo, los riesgos ordenados por importancia para el negocio y un plan de acción que dice qué hay que arreglar, en qué orden y por qué. Lo ejecuta el informático del cliente.
   - Una reunión de 45 minutos con el gerente para explicarle el informe.
   - Una llamada de 30 minutos con su informático para pasarle la parte técnica.
   - 30 días después del informe comprobando, con la sonda todavía instalada, que las correcciones han quedado bien.
   - **Descuento:** si contrata la vigilancia en los 30 días siguientes a la entrega del informe, le descuento el análisis entero, repartido en las tres primeras cuotas. Si antes hizo la revisión externa, le descuento además los 49 €.
   - **Sin garantía (ronda 24): la web no ofrece ninguna garantía.** La devolución "si no encuentro nada que mejorar" se quitó (ver "Probado y descartado").
3. **Vigilancia continua** — **190 €/mes + IVA, hasta 20 ordenadores, servidores incluidos** (sin "desde"). Incluye detección todos los días del año (fines de semana y festivos también), aviso al cliente y a su informático con qué hacer, revisión de la configuración de sus equipos e informe mensual con una sola cifra ("nivel de exposición") y su tendencia.
   - **Sin permanencia:** pago mes a mes. En la web solo se dice "Sin permanencia"; el plazo de preaviso para darse de baja va en el contrato, **no se publica**.
   - **Tiempos de aviso de alertas críticas: no se publican en la web.** Van en el contrato y se explican en la llamada (definición interna: horario de oficina de lunes a viernes de 9:00 a 18:00 con aviso en menos de 1 hora; fuera de él, como tarde a las 10:00 de la mañana siguiente, fines de semana y festivos incluidos). Es información para Mario, no para publicar.
   - **Número limitado de clientes**, para poder atenderlos a todos yo mismo. El número exacto no se publica.
4. **No hay servicio de corrección ni de respuesta a incidentes.** Bastión nunca toca los sistemas del cliente (la única excepción es instalar la sonda si no hay informático). No arreglo nada: digo qué hay que arreglar, en qué orden y por qué, y lo ejecuta el informático del cliente. Tampoco hago respuesta a incidentes ni análisis forense: si detecto un ataque en marcha, aviso al gerente y a su informático con los primeros pasos y les digo a quién acudir. La respuesta automática no se ofrece ni se menciona en la web.

- **Llamada de 10 minutos:** ya no aparece en la web (se retiró el enlace cal.com/10min el 27/11/2026). Si hace falta, se ofrece fuera de la web.
- **Correo:** contesto el mismo día laborable.
- **Si el cliente se da de baja:** le entrego todos sus informes y, si los pide, sus alertas en formato abierto (CSV) en un plazo de 30 días. Después borro sus datos y le envío un certificado de borrado. Su informático desinstala la sonda siguiendo mis instrucciones. **La entrega de alertas en CSV sigue siendo un compromiso, pero va en el contrato y no en la web** (la web solo dice "te entrego todos tus informes, después borro tus datos y te envío un certificado de borrado").
- **Diferencial principal: independencia** — no vendo nada más ni sustituyo al informático. También: trato directo conmigo, analista de ciberseguridad (sin comerciales ni intermediarios), sin licencias propietarias que suban en cada renovación, sin permanencia, tus datos son tuyos, transparencia.
- **Nota de arquitectura:** Wazuh corre en arquitectura multitenant sobre un servidor propio alquilado en Hetzner. Por eso **es falso decir "si lo dejas, el sistema sigue siendo tuyo"**: no hay un sistema individual que el cliente se lleve. Lo correcto es **"tus datos son tuyos: te los llevas en un formato abierto y borro el resto"**. Esta frase falsa no puede aparecer en ninguna parte de la web.

---

## 3. Reglas de copy (obligatorias)

1. **Se escribe para el gerente, no para un ingeniero.** Se vende su problema resuelto (seguir facturando el lunes), no la tecnología. Prohibido en el cuerpo de la web: CVE, CVSS, SCA, hardening, CIS Benchmarks, SecOps, superficie de ataque, fuerza bruta, postura de seguridad. Si un término técnico es imprescindible, se explica en la misma frase.
2. **Voz: primera persona del singular y tuteo** ("vigilo", "te aviso", "tu empresa"). Nunca "nosotros", "monitorizamos", "actuamos".
3. **Sin promesas absolutas** tipo "frenamos los ciberataques". Se vende detectar y avisar a tiempo.
4. **No prometer respuesta automática**, aislamiento de equipos ni bloqueos automáticos. El único plazo que se publica es la contestación del correo (mismo día laborable); los plazos de aviso de alertas no se publican (regla 17). La prudencia es un argumento de venta: *"No toco tus sistemas: te aviso y tu informático actúa."*
5. **Distinguir detección de respuesta.** La detección 24/7 es automática y sí se puede decir. Una respuesta humana 24/7 no: trabajo solo, y los plazos de aviso van en el contrato.
6. **Cero datos inventados.** Ni estadísticas sin fuente citada en la propia página, ni testimonios, clientes, logos, certificaciones o años de experiencia que yo no te haya dado. Si falta un dato, pregúntame. Si todavía no lo tengo, deja ese elemento comentado en el HTML con `<!-- TODO: ... -->`. Nunca lo publiques con texto de relleno.
7. **El código abierto no es el mensaje principal.** Es un argumento de cierre (sin licencias que suben en cada renovación, sin permanencia, tus datos son tuyos, todo revisable) y vive en la sección "por qué yo".
8. **CTAs específicos:** dicen qué recibes y cuánto dura. **Principal: "Pide tu revisión externa"** (hero, panel de la revisión, `#mario`, botón flotante y CTA final; en el menú, versión corta "Pide tu revisión") → https://cal.com/mariobastion/revision-externa. **"Pide tu análisis completo"** aparece en los paneles del análisis y de la vigilancia (y solo ahí) → https://cal.com/mariobastion/analisis-completo. `#contacto` lleva un único botón, el de la revisión externa. **La llamada de 10 minutos ya no aparece en la web.** Prohibido "Contactar", "Más información", "Ver servicios".
9. **Los títulos de sección hablan al lector**: dicen algo que piensa o la pregunta que el bloque responde. Nada de "Nuestros servicios" o "Sobre nosotros".
10. **Nunca atacar al informático o proveedor de IT del cliente.** Bastión es un complemento que le da visibilidad que hoy no tiene.
11. **Coherencia de nombre:** los tres pasos se llaman siempre "Revisión externa", "Análisis completo" y "Vigilancia continua". Nunca "chequeo", "prueba", "diagnóstico", "auditoría", "total" ni "sin compromiso" (el análisis es de pago); tampoco "vigilancia mensual" ni "servicio mensual".
12. **Nunca sugerir que yo actúo sobre los sistemas del cliente ni que respondo a incidentes.** Verbos permitidos referidos a mí: vigilo, detecto, aviso, explico, compruebo, guío. Prohibidos referidos a mí: arreglo, corrijo, configuro, ejecuto, aíslo, bloqueo, contengo, "respondo" en el sentido de responder a un incidente. **Esto incluye los metadatos** (title, description, keywords, JSON-LD): tampoco pueden mencionar respuesta a incidentes ni auditorías.
13. **Nunca publicar** el precio por equipo adicional ni el número máximo de clientes.
14. **Precios sin IVA, con el IVA indicado siempre.** En la escalera de `#como-trabajo` el IVA se dice **una vez**, en la nota "Precios sin IVA." bajo la frase de la cabecera, y no junto a cada precio. En el resto de la web (FAQ, metadatos...) los precios llevan "+ IVA".
15. **Los precios de lanzamiento o descuentos puntuales que pacte en llamadas nunca se publican en la web.**
16. **Ubicación: Albacete solo aparece en el pie de página (`.local-section` y `<footer>`), en el aviso legal y en la dirección postal del JSON-LD.** Nunca en el hero, titulares, títulos de sección, `title`, `description`, Open Graph, Twitter ni `keywords`. La web se vende para toda España y en remoto.
17. **La web no publica plazos de aviso como compromiso; van en el contrato.** Las únicas referencias horarias son la historia del punto ciego (`#historia`) y la tarjeta de ejemplo del hero. No escribas "menos de 1 hora", "antes de las 10:00", "horario de oficina" ni similares en ninguna otra parte (FAQ, metadatos, JSON-LD).
18. **La regla del gerente:** cada frase contesta a una de estas preguntas del gerente: ¿qué gano?, ¿qué me cuesta en dinero, tiempo o riesgo?, o ¿por qué me fío de ti? Si no contesta ninguna, fuera. Si contesta pero habla de cómo trabajo yo, se reescribe desde su lado. En las listas de los paneles de `#como-trabajo` no se repite lo que ya dice el escalón (los días, "Desde fuera", el plazo del informe).
19. **El nicho se nombra "asesorías y gestorías", y solo donde hace falta (ronda 14):** insignia del hero, metadatos, pie, título de `#datos` y el primer párrafo de `#mario`. En el resto de la web no se nombra el tipo de negocio: se le habla de "tú" ("qué puertas tienes abiertas", "no toco nada tuyo"). Donde haga falta un sitio físico, "oficina" (el titular dice "Tu oficina tiene alarma."). Nunca "solo para...". "Despacho" ya no se usa en el cuerpo de la web (solo queda en `keywords`: "ciberseguridad para despachos"); muchas asesorías no usan esa palabra. Excepciones con "empresa": "un número limitado de empresas" (FAQ 4), "empresas grandes" (`#mario`) y "cómo de expuesta está tu empresa" (panel de la vigilancia).
20. **La prueba del café (ronda 13):** cada frase tiene que sonar a como se lo diría yo a un gerente tomando un café. Fuera las fórmulas que suenan a anuncio o a texto de IA: la antítesis "X hace tal cosa. Y, no."; las tres frases cortas en espejo ("Yo vigilo. Tu informático arregla. Tú duermes tranquilo."); los eslóganes que no dicen nada concreto; y defenderme en negativo de algo que nadie ha preguntado ("No te vendo nada más"). **El titular parte de lo que el gerente ya piensa y acaba en una pregunta que él contesta con una imagen que ya conoce** (la alarma del local), no en una frase redonda; lo que no sabe (que los ataques llegan cuando no hay nadie, el fin de semana) se cuenta más abajo, en la tarjeta de aviso y en `#historia`. **"Puertas abiertas" es la idea central** (titular de `#contacto`, nota del hero, panel de la revisión, cierre de `#datos`) y no se añade en más sitios.
21. **Las cifras van exactas como las da la fuente, con la fuente enlazada en la propia página** (regla 6). El 88 % de Verizon es el porcentaje de brechas en pymes que incluyen ransomware, no el de pymes atacadas. Tres cifras en `#datos` y ninguna más; se revisan cada año.

---

## 4. Fallos conocidos en el archivo actual

Todos resueltos en la ronda 1.

1. ✅ **`#historia`** — sustituida por la línea de tiempo comparada (sección 6.1).
2. ✅ **`href="#servicios"`** — corregido, apunta a `#contacto`.
3. ✅ **Sección de contacto** — reescrita, ya no contradice el precio del chequeo.
4. ✅ `<h3 class="fade-in">Explicado en 3 pasos</h2><br>` — corregido.
5. ✅ **Metadatos** — reescritos, sin SecOps, en tono coherente, mencionan el Chequeo. El `const title` del frontmatter ya se usa.
6. ✅ **Tarjeta del hero:** ahora es un **"ejemplo de aviso" con formato de correo** (ver 6.8). La vista previa del informe del chequeo (cifras, semáforo, hallazgo) queda **eliminada**, HTML y CSS incluidos.
7. ✅ Texto en plural en `.local-section` y en los metadatos — corregido a primera persona.
8. ✅ El enlace a LinkedIn ya tiene `rel="noopener noreferrer"`.
9. ✅ El CTA del nav ya no dice "Contactar" (hoy dice "Pide tu revisión" y lleva a la reserva de la revisión externa).
10. ✅ **CSS huérfano** — eliminado tras confirmar que no se usaba.

**Riesgo cerrado:** la frase falsa "si lo dejas, el sistema sigue siendo tuyo" se encontró una vez (intro de `#por-que`) y se sustituyó en la ronda 2, tarea 1.

---

## 5. Estructura de la página

La lógica: arriba, el hero con su único botón (la revisión externa) y justo después el punto ciego (`#historia`), que explica por qué hace falta vigilar. Luego la escalera con precios (`#como-trabajo`) y, al final, quién soy, preguntas y el mismo CTA.

| # | id | Título visible | Estado |
|---|----|----------------|--------|
| 1 | `inicio` | Hero: "Tu oficina tiene alarma. / ¿Y tu servidor?" Insignia (`.hero-badge`): "Para asesorías y gestorías" (una sola línea hasta 320 px). Subtítulo: "Si un hacker se cuela, te aviso antes de que cause un desastre." Titular en dos líneas fijas (una frase por línea, ver sección 7). Nota, justo debajo del botón y en texto pequeño, en dos líneas: "Te enseño qué puertas tienes abiertas en internet." y, debajo, "49 € + IVA, pago único." (`.hero-note-precio`, mismo tamaño, `--text-dark`, peso 600, sin partirse), todo en Plus Jakarta Sans Columna derecha: tarjeta con formato de correo, etiquetada "Ejemplo: así te aviso un sábado" (ver 6.8; sin insignia "Alerta crítica"; ya no hay vista previa del informe). | Hecho. Un solo botón: "Pide tu revisión externa" → cal.com/revision-externa, en pestaña nueva (sin botón secundario). **Albacete no aparece en la portada ni en titulares ni en metadatos** (ver regla 16) |
| 2 | `datos` | "¿Por qué iban a atacar a una asesoría pequeña?" (etiqueta "Esto también va contigo") | Hecho. Fondo `--sky-warm`. Tres cifras con su fuente enlazada (ver 6.0a). No está en el menú |
| 3 | `historia` | "Viernes 18:00. Nadie está mirando." (etiqueta "El punto ciego") | Hecho, columna "Con Bastión" definitiva |
| 4 | `como-trabajo` | "Empieza por 49 € y sube cuando quieras." (etiqueta "Precios"; el `id` sigue siendo `como-trabajo`) | Hecho. Fondo `--sky-warm`. Escalera de tres escalones-pestaña (ver 6.0). Sustituye a las antiguas `#revision`, `#chequeo` y `#vigilancia` |
| 5 | `mario` | "Soy Mario." (etiqueta "Quién soy") | Hecho. Definitivo: sin píldoras |
| 6 | `preguntas` | "Preguntas frecuentes" | Hecho, reorganizada: 7 respuestas publicadas y 3 comentadas con TODO |
| 7 | `contacto` | CTA final (etiqueta "El primer paso"): `h2` "¿Qué puertas tienes abiertas en internet?", sin párrafo | Hecho. Un único botón, "Pide tu revisión externa" (revision-externa), y correo como alternativa discreta |

**Nav:** "Precios" → `#como-trabajo` (el texto del menú y la etiqueta de la sección dicen "Precios"; el `id` y las anclas de los escalones —`#revision`, `#analisis`, `#vigilancia`, `#chequeo`— no cambian) · "Quién soy" → `#mario` · "Preguntas" → `#preguntas` · botón destacado "Pide tu revisión" → **https://cal.com/mariobastion/revision-externa** (no es ancla interna). Igual en escritorio y en móvil.

**Fondos alternos** (el hero acaba en blanco; orden de la página): datos `--sky-warm` · historia blanco · precios (`#como-trabajo`) `--sky-warm` · mario `--navy` · preguntas blanco · contacto `--sky-warm`. Sin dos seguidas iguales tras quitar `#por-que` (ronda 17). (El `.panel-nota` de los paneles va en blanco para no perderse sobre el fondo `--sky-warm` de `#como-trabajo`.) Al insertar o quitar una sección, reordena los fondos para que no haya dos seguidas iguales.

---

## 6. Contenido de las secciones

### 6.0a Los datos (`#datos`)

Entre el hero y `#historia`, fondo `--sky-warm`. Etiqueta "Esto también va contigo"; `h2` *"¿Por qué iban a atacar a una asesoría pequeña?"*; `.section-desc`: *"Porque un hacker no elige por tamaño: rastrea internet buscando puertas abiertas y entra por la primera que encuentra."* **Tres cifras y ninguna más** (regla 21), en tres tarjetas (`.datos-grid` / `.dato`, tres en fila en escritorio, una columna a ≤960 px; sin iconos ni gráficos; la cifra en `--text-dark` a 800, no en coral ni ámbar; la tercera, más larga, a 1,6 rem y las otras a 2,6 rem, con la altura de la cifra fija para no descuadrar la fila):

1. **88 %** — *"de las brechas de seguridad en pymes incluyen secuestro de datos. En las grandes empresas, el 39 %."* Fuente: Verizon, Data Breach Investigations Report 2025 — https://www.verizon.com/about/news/2025-data-breach-investigations-report
2. **+26 %** — *"de incidentes gestionados por INCIBE en España en 2025 respecto a 2024. En total, 122.223."* Fuente: INCIBE, Balance de ciberseguridad 2025 — https://www.incibe.es/incibe/sala-de-prensa/incibe-detecto-mas-de-122000-incidentes-de-ciberseguridad-en-2025
3. **Casi 9 de cada 10** — *"secuestros de datos se lanzan fuera del horario de oficina."* Fuente: Sophos, 2026 — https://www.sophos.com/en-us/blog/stopping-real-world-attacks-lessons-for-business-leaders-from-the-2026-cyber-frontline

**Regla (ronda 14d):** el texto de cada tarjeta continúa la cifra y empieza en minúscula, de modo que cifra + texto se lean como una sola frase ("88 % de las brechas de seguridad en pymes incluyen secuestro de datos…"). Los tres enlaces abren en pestaña nueva (`target="_blank" rel="noopener noreferrer"`). Debajo, `.datos-cierre`: *"En la revisión externa te enseño qué puertas tienes abiertas tú."*, con "revisión externa" como enlace a `#revision`. **Orden de las tarjetas (ronda 14c):** 88 % (Verizon), +26 % (INCIBE), "Casi 9 de cada 10" (Sophos): la del 88 % contesta la pregunta del título y la de Sophos acaba en "fuera del horario de oficina", que prepara `#historia`; la tercera es la que lleva la cifra más pequeña (`.dato:nth-child(3)`) (que abre su escalón en `#como-trabajo`). Sin botón nuevo y sin entrada en el menú. Las cifras las dio Mario con sus fuentes; **no se han verificado desde aquí** (sin acceso a esas páginas).

### 6.0 Precios (`#como-trabajo`)

Sustituye a las antiguas `#revision`, `#chequeo` y `#vigilancia` (ronda 11). Va justo después de `#historia`, fondo blanco. La cabecera (`.section-label` "Precios", `h2` "Empieza por 49 € y sube cuando quieras." (`49&nbsp;€`; la nota "Precios sin IVA." ya cubre el IVA de ese precio), `.section-desc`) lleva `fade-in`; **la escalera no lleva `fade-in`**, tiene su propia animación de entrada.

- `.section-desc`: *"Lo que pagas en un paso te lo descuento del siguiente."* y, debajo, la nota pequeña `.nota-iva`: *"Precios sin IVA."*
- **Pista encima de las columnas (ronda 26):** línea fija `.escalera-pista` "Pulsa en cada paso para ver qué incluye.", con un icono de mano señalando (Lucide `pointer`, sin movimiento, del color del texto), en Plus Jakarta Sans 1rem, peso 600, `--teal-dark`; igual en móvil. **Pulsación:** cuando termina la subida de las columnas (≈1,6 s), la del análisis hace una sola vez un gesto de pulsar (`@keyframes peldano-pulsar`, .4 s: baja 4 px y encoge un 2 % y vuelve) sin cambiar el panel abierto; solo ocurre si hubo animación de subida, y con "reducir movimiento" no se mueve nada. Las columnas ya tenían cursor de mano y efecto al pasar el ratón (`.peldano:hover .bloque` sube 4 px). **Motivo:** en pruebas con dos gerentes de 50–60 años, ninguno vio que las columnas se podían pulsar.
- **Escalera** (`.escalera`, `role="tablist"`): tres escalones que son pestañas (`.peldano`), de menor a mayor, con un bloque de color cuya altura crece (`.bloque--1/2/3`) y un número grande de días:
  - **Revisión externa** — etiqueta "Primer paso" (`.empieza`, con `white-space: nowrap` para que quepa en una línea a 320 px; ronda 19c; motivo: el título de la sección ya dice "Empieza por 49 €" y "Empieza aquí" repetía la orden; "Primer paso" describe y coincide con la etiqueta de `#contacto`); *"49 € pago único"*; bloque "2 días" / "Desde fuera".
  - **Análisis completo** — *"390 € pago único"* (sin nada debajo del precio desde la ronda 24); bloque "14 días" / "Por dentro y por fuera".
  - **Vigilancia continua** — *"190 €/mes"* (sin nada debajo del precio desde la ronda 24d); bloque "365 días" / "Fines de semana incluidos", con un radar animado (`.radar`).
- **Panel** (`.panel`, uno por escalón; solo se ve el del escalón elegido): título `h3.panel-tit`, lista con ✓ (`.panel-lista`, mismo estilo que tenía `.incluye-list`), una nota (`.panel-nota`) y un botón `.btn .btn-primary`:
  - *Qué incluye la revisión externa*: qué puertas tienes abiertas en internet: correo, dominio y web · si alguien puede mandar correos a tus clientes haciéndose pasar por ti · te explico en 15 minutos qué mejorar primero, y te lo dejo en una página · no toco nada tuyo: lo reviso todo desde fuera (el plazo de 2 días ya está en el escalón). Botón "Pide tu revisión externa" → revision-externa y, debajo, sin caja y alineada a la izquierda (`.panel-pie`, ronda 24f): "Si después haces el análisis completo, te descuento los 49 €." (`--text`, 7,0:1 sobre `--sky-warm`).
  - *Qué incluye el análisis completo* (lista nueva, ronda 24b): la revisión externa · 14 días vigilando dentro de tu red: vulnerabilidades, configuraciones inseguras, accesos raros y programas maliciosos · un informe para ti y una lista técnica para tu informático, con qué arreglar primero · tu correo, protegido para que nadie escriba a tus clientes usando tu dirección. Sin nota (`.panel-nota`) desde la ronda 24: solo el botón "Pide tu análisis completo" → analisis-completo. **Motivo del tercer punto (ronda 16d):** "tu informático" salía en dos puntos seguidos; "primero" sustituye a "en qué orden"; la reunión con el gerente y la llamada con su informático ya están descritas en la sección 2. **Motivos (ronda 16c):** el panel del análisis no decía que se instala algo ni quién lo instala (la sonda la instala el informático, regla 12); el panel de la vigilancia habla ahora como el hero ("hacker", "os aviso"); "sistemas" era jerga. **Ronda 24:** fuera "con una sonda que instala tu informático" (la palabra "sonda" no aparece en el texto visible de la web) y fuera la garantía ("Con garantía" bajo el precio y la nota del panel).
  - *Qué incluye la vigilancia continua*: vigilo tu red todos los días, fines de semana y festivos incluidos · si un hacker se cuela, os aviso a ti y a tu informático con lo que hay que hacer · cada mes, un informe con una sola cifra: cómo de expuesta está tu empresa · hasta 20 ordenadores, servidores incluidos. Botón "Pide tu análisis completo" → analisis-completo y, **debajo del botón, sin caja** (`.panel-accion` > `.panel-pie`, rondas 24e–24f; mismo estilo que la nota del hero: Plus Jakarta Sans .9rem, alineado a la izquierda con el botón, `text-wrap: pretty`), dos líneas: "Empezamos siempre por el análisis, para comprobar que no se ha colado nadie." (`--text`, 7,0:1 sobre `--sky-warm`) y "Sin permanencia." (`.panel-pie-fuerte`, `--text-dark`, peso 600, 13,8:1).
- **Decisiones de diseño:** cada escalón es una pestaña y, además, cada panel lleva **flechas de paso anterior y siguiente junto a su título** (la de siguiente en teal para invitar a subir; en los extremos, la que no lleva a ningún sitio queda desactivada; sin JS no se muestran). Precio con **solo la cifra en negrita** y la forma de pago del mismo tamaño y color, **sin negrita**. En móvil, "pago / único" en **dos líneas a la derecha de la cifra**. **Bajo los precios de los escalones ya no hay etiquetas** (ronda 24d); **las notas de los paneles van debajo del botón, sin caja, alineadas a la izquierda y ocupan el ancho de su botón** (`text-wrap: pretty`, no `balance`: con `balance` el texto saltaba a dos tercios y dejaba hueco a la derecha; rondas 24e–24g; misma separación de .7 rem entre botón y nota en la revisión y en la vigilancia; el análisis no lleva nota); "No toco nada tuyo: lo reviso todo desde fuera" va en la lista de la revisión, cuyo panel es el que se ve al llegar. Animación de entrada de algo más de un segundo y medio, **una sola vez** (los escalones suben de menor a mayor; sin animación con "reducir movimiento"). **Enlaces directos a cada escalón:** `#revision`, `#analisis`, `#vigilancia` (y el antiguo `#chequeo`) abren su escalón y llevan a la sección.
- Ajuste previsto, no aplicado: si a 360 px "pago / único" se va debajo de la cifra, cambiar `min(1.1rem, 4.7vw)` por `min(1.05rem, 4.5vw)` en `.peldano-precio` (≤640px).

### 6.1 Historia — línea de tiempo comparada (`#historia`)

Dos columnas (una en móvil). **Alineación en escritorio (ronda 20b):** en más de 960 px las dos columnas comparten las mismas filas (etiqueta + 4 momentos) con CSS Grid y `subgrid`: `.historia-grid` define las filas, `.historia-col` ocupa las 5 (`grid-row: 1 / span 5`) y la línea de tiempo (`.historia-timeline`, filas 2–5) las hereda, así que viernes con viernes, sábado con sábado, domingo con domingo y lunes con lunes quedan a la misma altura (la del lado más alto) y las dos tarjetas acaban igual. Está dentro de `@media (min-width: 961px)`; en ≤960 px queda el diseño anterior. Sin soporte de subgrid, `grid-template-rows: subgrid` se ignora y cada columna apila sus momentos con su altura (no se rompe). **No envolver estas reglas en `@supports`:** anidado dentro de `@media` el compilador de Astro lo descartaba y el servidor de desarrollo seguía sirviendo el CSS antiguo. La alineación se había roto cuando los textos de "Con Bastión" se acortaron (el lunes de Bastión subía unos 60 px respecto al de la izquierda). Si cambias el número de momentos, cambia también `repeat(4, auto)`, `span 5` y `span 4`. Izquierda "Sin vigilancia", en coral (`--coral`, `--coral-bg`). Derecha "Con Bastión", en teal. **Mismos cuatro momentos en las dos columnas, alineados.** El último paso de cada columna, destacado.

Descripción: *"A las 21:47 se cuela alguien. Esto es lo que puede pasar en tu oficina un fin de semana cualquiera."*

**Maquetación de la descripción (ronda 15b):** va en dos líneas dentro del mismo `.section-desc`. La primera, "A las 21:47 se cuela alguien." (`.historia-gancho`, `display:block`), en negrita (700), `--text-dark` y 1,1 rem, con "21:47" en `<time>`, IBM Plex Mono (`--mono`) y `--coral`, como las horas de la columna "Sin vigilancia". La segunda, "Esto es lo que puede pasar en tu oficina un fin de semana cualquiera.", con el estilo normal de `.section-desc`. Motivo: la primera frase es el suceso y tiene que pesar más que la frase que lo enmarca; el `h2` sigue siendo lo más grande de la sección. El margen inferior del `.section-desc` (espacio hasta las columnas) no cambia.

**Sin vigilancia**
- Viernes, 21:47: Se cuela por un acceso remoto mal cerrado. Nadie se entera.
- Sábado: Se mueve a sus anchas por tu red. Tiene todo el fin de semana por delante.
- Domingo: Secuestra tus archivos y tus copias de seguridad. Ya no hay marcha atrás.
- Lunes, 8:00: Te piden dinero por devolverte tus archivos. Y no puedes presentar los impuestos de tus clientes.

**Con Bastión** (definitivo, ya se puede publicar)
- Viernes, 21:47: Me salta la alerta en cuanto entra.
- Sábado, antes de las 10:00: Os aviso a ti y a tu informático. Él cierra el acceso con mis indicaciones.
- Domingo: Tus archivos y tus copias de seguridad siguen intactos.
- Lunes, 8:00: Trabajas con normalidad.

**Lunes de "Sin vigilancia" (ronda 15e):** "Te piden dinero por devolverte tus archivos. Y no puedes presentar los impuestos de tus clientes." Motivo: la historia no decía que piden un rescate, que es lo que define el secuestro de datos; así se entiende qué es el ransomware sin explicarlo.

**Motivos de los textos (ronda 15):** "se cuela" deja claro que es alguien con malas intenciones y es el mismo verbo del hero; "secuestra" es la palabra que usa la web en lugar de "cifra"; "la sonda" aún no se ha explicado en este punto de la página; antes el informático cortaba el acceso el domingo aunque el aviso llegaba el sábado (ahora lo cierra tras el aviso, igual que dice la tarjeta del hero); "No espera al lunes" repetía "en cuanto entra"; "Sin tecnicismos" lo dice en vez de demostrarlo (lo demuestra la tarjeta del hero). Las horas no cambian y cuadran con la tarjeta (entrada el viernes a las 21:47, aviso el sábado a las 08:40).

> No uses nunca "Aíslo el equipo afectado" ni "La amenaza ya está contenida": prometen una respuesta que no existe (reglas 4, 5 y 12).

### 6.3 Tu informático (`#por-que`) — eliminada en la ronda 17

La sección se eliminó entera (etiqueta "Tu informático", `h2` "Ya tienes informático. Yo trabajo con él.", su párrafo y su CSS `.por-que`). Motivo: contaba algo que la página ya demuestra (la tarjeta del hero va "para ti y tu informático", la historia dice que él cierra el acceso, y en los precios instala la sonda, tiene su reunión y recibe los avisos). La objeción "ya tengo informático" va donde van las objeciones: la pregunta frecuente "¿Esto no lo hace ya mi informático?" (6.5). Ningún enlace apuntaba a `#por-que`. El plan de respaldo (alertas críticas también al informático) sigue pendiente en la sección 8 y su TODO vive solo en la FAQ "¿Eres tú solo?".

### 6.4 Quién soy (`#mario`) — hecho

Todo lo siguiente es **definitivo**. Etiqueta (section-label): "Quién soy". Título (`h2`): "Soy Mario." Cargo: "Fundador y analista de ciberseguridad" (sin "Mario —": el nombre ya sale en el título). Texto en **dos párrafos** (ronda 18c; la última frase es otra idea y sola pesa más): *"Llevo casi 7 años vigilando redes de empresas grandes. Ahora hago lo mismo para asesorías y gestorías."* y, debajo, *"Si me escribes, te contesto yo."*, con **"me escribes" como enlace** mailto a info@bastiondefensa.com, asunto "Consulta desde la web", igual que en `#contacto`, subrayado en `--teal-light` sobre el navy (6,7:1) (ronda 25; motivo: la frase invita a escribir y ahora da el medio, sin ensuciar el texto con la dirección ni añadir un tercer botón) (ya no va "Trabajo en remoto con empresas de toda España.") **Foto:** a la izquierda, en un círculo de 150 px (`.mario-avatar`, borde teal tenue), va una foto real: `<img src="/mario-bastion.webp">` (`public/mario-bastion.webp`), `alt` "Mario, analista de ciberseguridad en Bastión", `loading="lazy"`, `object-fit: cover`, ampliada un 20 % (`transform: scale(1.2)`) y encuadrada con `object-position: center 20%`; esos ajustes están en línea en el `<img>`. Ya no hay inicial en el círculo. **Sin píldoras** (se eliminaron "Sin comerciales" y "Hablas siempre conmigo", y su CSS `.pills` / `.pill` / `.pill-dot`, que no se usaba en ninguna otra sección). **Botones (ronda 18d, `.mario-btns`):** dos en una fila (hueco de 1 rem, `flex-wrap`; en ≤960 px centrados y, si no caben, uno debajo del otro): primero el principal, "Pide tu revisión externa" (`.btn .btn-primary`, → cal.com/revision-externa, `target="_blank"`, `rel="noopener noreferrer"`), y al lado, como secundario, LinkedIn ("Mi perfil en LinkedIn", outline con su estilo actual sobre el fondo navy, `rel="noopener noreferrer"`). Motivo: es el momento de más confianza de la página y LinkedIn no debe ser la salida principal. **Motivos (ronda 18e):** "Tu servidor lo vigilo yo" respondía al titular antiguo del hero y en letra grande sonaba enfático; el párrafo nombra el nicho y quita la frase literaria. **Motivos (ronda 18):** "Mario" salía dos veces seguidas (título y cargo); "que no tienen a nadie" sonaba a lástima; el botón ("Ver perfil profesional en LinkedIn") era largo.

Los "7 años de experiencia en grandes empresas" ya no aparecen en esta sección; el dato sigue decidido en la sección 8 por si se reutiliza en otro sitio.

### 6.5 Preguntas frecuentes (`#preguntas`)

Sin etiqueta (section-label): se quitó "Sin letra pequeña" y no se sustituye por otra. Solo el título "Preguntas frecuentes".

Con `<details>` y `<summary>`, sin JavaScript. Las preguntas van con las palabras del cliente. Donde la respuesta dependa de algo pendiente, la pregunta queda comentada con TODO.

**Todos los `<details>` llevan `name="faq"`: solo puede haber una pregunta abierta a la vez** (acordeón nativo de HTML, sin JavaScript). Los 3 comentarios TODO de preguntas pendientes llevan un recordatorio de que, al publicarlas, su `<details>` debe ser `class="faq-item" name="faq"`.

Solo 6 preguntas visibles (ronda 17b; antes había 12). **Ronda 20 (prueba del café):** "es a propósito" y "plazos acordados" sonaban a empresa; "se cuela" se repetía (ahora "que no entre nadie"); el gerente dice "ordenadores", no "equipos"; "Trabajas con normalidad." a secas contrasta más con el lunes de la otra columna. **Orden: como las va pensando el gerente**: si lo necesita, cuánto cuesta, si puede fiarse, si le compensa y cómo salir.

1. **¿Esto no lo hace ya mi informático?** No. Él se encarga de que todo funcione, y yo vigilo que no entre nadie, también cuando él no está. Si veo algo, se lo digo para que actúe. *(Regla 10: nada ataca al informático.)*
   - *[Comentada con TODO tras esta pregunta: "¿Y si no tengo informático?", pendiente de que Mario tenga su lista de profesionales de confianza.]*
2. **¿Esto no lo hace ya mi antivirus?** El antivirus es la cerradura: intenta que no entre nada. Yo soy la alarma: si alguien se cuela, te aviso. *(Ronda 18b, motivo: usa la misma imagen que el titular del hero, cerradura y alarma.)*
3. **¿Cuánto cuesta?** Lo que pagas en un paso te lo descuento del siguiente. La revisión externa cuesta 49 € + IVA, pago único. El análisis completo, 390 € + IVA, también pago único, y si antes has hecho la revisión, te descuento los 49 €. La vigilancia continua, 190 €/mes + IVA, hasta 20 ordenadores con los servidores incluidos, y siempre empieza por el análisis: si la contratas en los 30 días siguientes, el análisis te sale gratis. Sin coste de licencias.
4. **¿Eres tú solo? ¿Qué pasa si no estás?** Sí. Por eso trabajo con pocas empresas: para poder atenderlas yo. La vigilancia funciona sola día y noche, y los plazos de aviso van por escrito en tu contrato. *(Frase del respaldo comentada con TODO hasta que yo confirme las alertas al informático.)*
   - *[Comentada con TODO tras esta pregunta: "¿Y si detectas un ataque en marcha?" (pendiente del especialista en respuesta a incidentes).]*
5. **¿Y si nunca pasa nada? ¿Pago por nada?** Como con la alarma de la oficina: no la pagas para que suene, sino para enterarte si alguien entra. Y cada mes sabes cómo de expuesta está tu empresa.
6. **¿Tengo permanencia? ¿Qué pasa si lo dejo?** No hay permanencia: pagas mes a mes. Te entrego todos tus informes, después borro tus datos y te envío un certificado de borrado.
   - *[Comentada con TODO tras esta pregunta: "¿Ves los datos de mis clientes o mis correos?" (pendiente del contrato RGPD y de confirmar dónde está el servidor).]*

**Eliminadas** (ya no se publican, ni sueltas ni fusionadas salvo donde se indica): "¿Qué recibo exactamente con el chequeo?", "¿Tengo que parar la empresa para instalarlo?", "Si usas herramientas de código abierto, ¿qué te estoy pagando?". Las preguntas "¿me apagas el servidor?" y "¿Arreglas tú lo que encuentras?" se fusionaron en la 5; "¿Tengo que firmar permanencia?" y "¿Qué pasa con mis datos si lo dejo?" se fusionaron en la 7.

### 6.6 CTA final (`#contacto`) y botón flotante

- Etiqueta (`.section-label`): *"El primer paso"*. Título (`h2`): *"¿Qué puertas tienes abiertas en internet?"*. **Sin párrafo de apoyo** (ronda 19): el `h2` va directo a los botones (`.cta-box h2 { margin-bottom: 2rem }`). Motivo: al final de la página el gerente ya lo ha leído todo y necesita el botón; el precio va en la página de reserva de Cal (ver pendiente en la sección 8).
- Botón principal: "Pide tu revisión externa" → **https://cal.com/mariobastion/revision-externa**, con `target="_blank"` y `rel="noopener noreferrer"`. Mismo enlace en el botón del hero ("Pide tu revisión externa"), en el del nav ("Pide tu revisión") y en el flotante.
- **Un único botón** (ronda 19b): no hay botón secundario ni de llamada de 10 minutos. Motivo: la revisión externa es lo que contesta el título y un solo botón decide mejor que dos.
- Línea pequeña bajo los botones: *"¿Prefieres escribir? info@bastiondefensa.com"*, con el correo como mailto (asunto "Consulta desde la web"), texto pequeño y discreto. No se añade en el hero.
- Botón flotante (`.btn-flotante-icono`, ronda 22): enlace de la revisión (**https://cal.com/mariobastion/revision-externa**, `target="_blank"`, `rel="noopener noreferrer"`), `aria-label` "Pide tu revisión externa". **Solo en móvil (≤640 px)**; en pantallas mayores va oculto (el menú ya tiene fijo "Pide tu revisión"). Píldora con icono de calendario + texto "Pide tu revisión", fondo `--teal-dark` y texto blanco. Con JS aparece solo cuando el botón del hero ya no está a la vista y desaparece si vuelve a verse, y también se esconde mientras se ven los botones de los paneles, `#mario`, `#contacto` o las preguntas (para no taparlos; IntersectionObserver, clase `.oculto`); sin JS se ve siempre. Con "reducir movimiento" no hay transición.
- Hero: un solo botón ("Pide tu revisión externa"), con la nota "Te enseño qué puertas tienes abiertas en internet." y, en una segunda línea, "49 € + IVA, pago único." debajo. **Colores (ronda 21f):** la primera línea en `--text` (gris normal; antes `--text-light`, con solo 2,4–2,6:1 sobre el fondo del hero) y la del precio en `--text-dark`, peso 600, para que destaque más; **letra (ronda 21h): Plus Jakarta Sans (`--font`) a .9rem (.85rem en móviles bajos), sin espaciado extra** (antes IBM Plex Mono, que se reserva para datos y etiquetas —horas, "Ejemplo: así te aviso un sábado"—: en una frase parecía letra pequeña de contrato, y el precio no debe parecerlo); contrastes sobre el degradado del hero (`--sky-warm` → blanco): `--text` 7,0–7,6:1 y `--text-dark` 13,8–14,9:1, ambos por encima de 4,5:1 (ronda 21b; motivo: el botón lleva directo a la reserva de Cal y quien lo pulsa no ha visto los precios, y "pago único" evita que piense que son 49 € al mes; regla 14: lleva "+ IVA"). Insignia: "Para asesorías y gestorías". Titular: `h1` con dos `span.h1-line` (`display:block`): "Tu oficina tiene alarma." (teal) y "¿Y tu servidor?" (`--text-dark`), con espacios de no separación en "tiene alarma." y "tu servidor?". Subtítulo: "Si un hacker se cuela, te aviso antes de que cause un desastre."

### 6.7 Metadatos — hecho

Title, description, og, twitter y JSON-LD reescritos en la ronda 1. Si añades el precio o el calendario en algún metadato, respeta la regla 13.

- `serviceType` del JSON-LD: `["Ciberseguridad para Asesorías y Gestorías", "Vigilancia de Ciberseguridad para PYMEs", "Análisis Completo de Seguridad Informática", "Revisión Externa de Seguridad"]` (quitados "Auditoría de Seguridad" y "Respuesta ante Incidentes" — regla 12). La `description` del JSON-LD dice "Vigilancia de ciberseguridad para asesorías, gestorías y PYMEs, incluidos fines de semana y festivos. Análisis completo, vigilancia continua y trato directo, sin comerciales. En toda España."
- `keywords`: quitados "respuesta incidentes ciberseguridad" y "auditoría seguridad informática" (regla 12) y "ciberseguridad Albacete" (regla 16). Desde la ronda 12, contenido completo (ronda 14 añade "ciberseguridad para asesorías" al principio): `ciberseguridad para asesorías, ciberseguridad para gestorías, ciberseguridad para despachos, seguridad informática asesorías, seguridad informática España, vigilancia ciberseguridad PYME, análisis de seguridad informática, continuidad operativa, Wazuh, bastión defensa`.
- `title`: *"Bastión Defensa | Ciberseguridad para asesorías y gestorías"*. `description` (y por tanto Open Graph y Twitter, que la reutilizan): *"Vigilo el servidor y los ordenadores de tu asesoría, también los fines de semana."* Sin precio desde la ronda 27e. Sin Albacete (regla 16). El pie (`.local-section`) dice: "Vigilo servidores y ordenadores de asesorías, gestorías y PYMEs en Albacete, Castilla-La Mancha y toda España. Análisis completo, vigilancia continua y trato directo, sin comerciales."
- **Imagen para compartir (ronda 27):** `public/bastion-og.jpg` (1200×630), en `og:image` y `twitter:image` (`https://www.bastiondefensa.com/bastion-og.jpg`), con `og:image:width` 1200, `og:image:height` 630 y `og:image:alt` (el mismo texto en `twitter:image:alt`) "Tu oficina tiene alarma. ¿Y tu servidor? Bastión Defensa, ciberseguridad para asesorías y gestorías". Lleva solo el logo, el `h1` del hero ("Tu oficina tiene alarma." en teal / "¿Y tu servidor?" en navy) y el radar de la vigilancia con un punto coral; sin etiqueta, subtítulo, dominio, precios ni fotos (versión del 04/12, que sustituyó a una primera con etiqueta, subtítulo y dominio). **Hay que rehacerla si cambia el `h1` del hero.** `og:title`/`twitter:title` y `og:description`/`twitter:description` reutilizan `title` y `description`.
- JSON-LD: `description` termina en "En toda España."; `areaServed` solo `España`; sin campos de precio (`offers`/`price`), no se añaden. Se mantiene `address.addressLocality: Albacete` porque es la dirección postal de la empresa, igual que en el aviso legal.

### 6.8 Tarjeta del hero — hecho

Columna derecha de `.hero-inner`: un **ejemplo de aviso con aspecto de correo** (`.aviso-wrap` > `.aviso-caption` + `article.aviso-card`). Sustituye a la vista previa del informe del chequeo, que se eliminó (HTML y CSS `.trust-card` / `.report-*`).

Textos exactos (no cambiar sin avisarme):
- Etiqueta (`.aviso-caption`): **"Ejemplo: así te aviso un sábado"**. Color `--text` (ronda 21g; antes `--text-light`, con solo ~2,4–2,6:1 sobre el fondo del hero; ahora 7,0–7,6:1): es la etiqueta que declara que la tarjeta es un ejemplo (regla 6) y tiene que leerse bien aunque no destaque. Tamaño, letra y mayúsculas sin cambios. `aria-label` de la tarjeta: "Ejemplo de aviso: alguien ha entrado en tu servidor".
- Remitente: avatar `.aviso-avatar`, un círculo teal de 40 px con la letra **"M"** blanca en negrita (`aria-hidden`); **en el código sigue siendo la "M", no hay foto en la tarjeta del hero** (la foto de Mario solo está en `#mario`); **"Mario de Bastión"**; **"Para ti y tu informático"**; hora **"Sáb 08:40"**.
- **Sin insignia** "Alerta crítica" ni punto pulsante (quitados en la ronda 12b, con su CSS).
- Titular (un `<p>`, no un encabezado): **"Anoche, a las 21:47, alguien entró en tu servidor"** (la hora en `<time>`).
- Cuerpo: **"Qué tiene que hacer tu informático:"** y lista numerada: **1. Cerrar ese acceso remoto. 2. Cambiar la contraseña de la cuenta que usaron.**

Reglas:
- Es un **ejemplo declarado**: la etiqueta "Ejemplo: así te aviso un sábado" va **siempre visible** (regla 6, cero datos inventados presentados como reales).
- **Sin más texto, sin iconos y sin cajas**: tiene que parecer un correo, no una app.
- El titular es un `<p>`: sigue habiendo **un solo `h1`** y la estructura de encabezados no cambia.
- **Las horas deben cuadrar** con la columna "Con Bastión" de `#historia`: entrada el viernes a las 21:47 y aviso el sábado a las 08:40 (la historia dice "antes de las 10:00"). Si cambias la hora de entrada o la del aviso, revisa los dos sitios a la vez. Son las únicas referencias horarias permitidas en la web (regla 17). Las acciones (cerrar el acceso, cambiar la contraseña) las hace el informático, nunca yo (regla 12).
- Tokens añadidos al `:root` para esta tarjeta: `--coral-light`, `--coral-glow`, `--line-dark`, `--shadow-xl`. Reutiliza `--navy-light`, `--sky` y `--text-light`, que ya existían.
- Responsive: ≤960px la tarjeta pasa debajo de los botones (`.aviso-wrap { max-width: 420px }`); ≤640px, `.aviso-card` con menos relleno y `.aviso-title` a 1.3rem. Misma animación de entrada que tenía la tarjeta anterior (`fadeUp`, en `.aviso-wrap`).

---

## 7. Convenciones técnicas

- Proyecto Astro. La landing es **un único archivo `.astro`** con todos los estilos en el `<style>` del `<head>` y las variables en `:root`.
- Añade el CSS nuevo en ese mismo `<style>`, con un comentario de cabecera por sección (`/* VIGILANCIA */`), siguiendo el estilo existente. **No crees componentes ni archivos nuevos** salvo que te lo pida.
- **Reutiliza clases existentes:** `.container`, `.section-label`, `h2`, `.section-desc`, `.btn`, `.btn-primary`, `.btn-outline`, `.fade-in`. (Las clases `.svc-*`, `.price-*` e `.incluye-*` se eliminaron en la ronda 11 al desaparecer las tres secciones de la oferta.)
- **Nada de colores escritos a mano:** usa los tokens (`--navy`, `--teal`, `--amber`, `--coral`, `--text`, `--border`...) y, si hace falta uno nuevo, añádelo al `:root`.
- Tipografía: Plus Jakarta Sans para el texto, **incluidos los precios de la escalera** (cifra en 700, forma de pago en 400); IBM Plex Mono solo para datos y etiquetas (horas, números de paso, "Ejemplo: así te aviso un sábado"); **la nota del hero va en Plus Jakarta Sans** (ronda 21h), porque en mono una frase parece letra pequeña de contrato.
- **Fuentes servidas desde `/public/fonts` (woff2), nunca desde Google Fonts, por el RGPD. Los archivos de fuente deben estar en git.** Son 3 archivos: `PlusJakartaSans-Variable.woff2` (variable, `wght` 200–800, declarada como `font-weight: 400 800`), `IBMPlexMono-Regular.woff2` (400) e `IBMPlexMono-Medium.woff2` (500). Rutas absolutas desde la raíz (`/fonts/...`), `font-display: swap`, mismo nombre de familia en `@font-face` que en `--font` / `--mono`, y el mismo bloque `@font-face` en `index.astro` y `legal.astro`. Si añades un peso o una fuente nueva, añade el `.woff2` a `public/fonts/` **en el mismo commit** que el `@font-face`.
  - **Lección (28/09 → 08/10):** el commit del 28/09 subió el `@font-face` pero **no** los `.woff2`, así que producción pedía `/fonts/...`, recibía 404 y mostraba la fuente del sistema. Los archivos se subieron el 08/10 (`fa0d230`) y desde entonces producción sirve las fuentes bien (comprobado: 200, `font/woff2`, y tipografía idéntica a local píxel a píxel). Si alguien sigue viendo la fuente de reserva tras un despliegue, suele ser caché del navegador o de Cloudflare: recarga forzada (Ctrl+Shift+R) o purgar caché en Cloudflare.
- **Titular del hero: una frase repartida en dos líneas fijas ("Tu oficina tiene alarma." / "¿Y tu servidor?"), con `text-wrap: balance`; nunca una palabra sola en una línea.** Tamaño único en todas las anchuras: `clamp(2.2rem, 5vw, 3.4rem)` (ronda 13c; sin media queries propias, ni en móvil ni en móviles bajos). Motivo: el recorte anterior (4vw en escritorio y 1.85rem en móvil) existía porque "Los ciberataques, no." / "Si se cuelan en tu servidor," no cabían; la 2ª línea actual es corta. Medido con Plus Jakarta Sans 800: "¿Y tu servidor?" mide ~258 px en móvil (35,2 px) y cabe desde 320 px (282 disponibles); a 961 px (48 px de letra) mide ~353 de 433 junto a la tarjeta de 400 px. "Tu oficina tiene alarma." (~398 px en móvil, ronda 13d) se reparte en "Tu oficina / tiene alarma." (espacio duro en "tiene alarma.", 166 y 226 px) en móvil y en 961–1366 px; a 768 px (~434 de 704) cabe en una línea. Si cambias el texto o el tamaño, vuelve a medir.
- **Regla de color del teal (ronda 22): `--teal-dark` para los botones principales (`.btn-primary`; hover en `--teal`) y para el texto pequeño sobre fondo claro** (etiquetas de sección, insignia del hero, enlaces, etiqueta "Primer paso", avatar de la tarjeta, etiqueta y hora de "Con Bastión"); **`--teal` solo para lo grande y lo que no es texto** (primera línea del `h1`, iconos, marcas ✓, puntos y líneas de la historia, la pista y los bloques de color de los escalones). **Texto pequeño nunca por debajo de 4,5:1** (texto grande, como el `h1`, al menos 3:1). Medido: blanco sobre `--teal-dark` 5,5:1 (sobre `--teal` era 3,7:1); `--teal-dark` sobre blanco 5,5:1, sobre `--sky-warm` 5,1:1, sobre el fondo de la insignia 4,6:1 y sobre el de "Con Bastión" 5,0:1; `--teal` en el `h1` 3,5:1 (≥3:1). **`--text-light` solo sobre fondo oscuro** (tarjeta de aviso, 6,5:1) o para lo decorativo: sobre fondo claro da 2,4–2,6:1 y se usa `--text` (7,0–7,6:1) en el pie, las fuentes de `#datos` y la línea del correo. **Excepción a la regla: el botón del menú (`.nav-cta`, "Pide tu revisión") va en `--navy`** para no competir con el del hero. Pendiente conocido: el texto pequeño blanco de `.bloque--2` ("Por dentro y por fuera") sobre `--teal` da 3,7:1.
- **Iconos:** SVG en línea, estilo Lucide (viewBox 24×24, stroke 2, `currentColor`). Sin emojis.
- **Iconos de tarjetas:** ya no hay tarjetas con icono (`.svc-card`, `.svc-icon` se eliminaron en la ronda 11). Si vuelven, siempre en teal (`--teal-bg` / `--teal`): ámbar y coral se reservan para riesgos y alertas (`--amber`, `--amber-bg`, `--coral` siguen en `:root`).
- **Animaciones:** clase `fade-in` en lo que deba aparecer al hacer scroll. **Excepción: la escalera de `#como-trabajo` no lleva `fade-in`**: tiene su propia animación (`.escalera.anim` / `.en-vista`, activadas por JS una sola vez y solo si al cargar no está a la vista y no se ha pedido "reducir movimiento").
- **Tokens nuevos en `:root` (ronda 11):** `--teal-dark: #0f766e`, `--radar-barrido: rgba(20,184,166,.38)`, `--radar-anillo: rgba(20,184,166,.16)`.
- **JavaScript de las pestañas imprescindible:** `#como-trabajo` necesita el `<script>` de `index.astro` (pestañas, flechas, teclado: flechas, Inicio y Fin; enlaces directos y animación). **Sin JS se ven los tres paneles** (y las flechas no se muestran).
- **Responsive:** breakpoints a 960px y 640px. Toda rejilla nueva pasa a una columna. Revisa a 375px de ancho que no haya scroll horizontal.
- **Altura de la barra en `--nav-h`.** `--nav-h` es la **altura real de la barra fija, borde de 1px incluido**: 87px en escritorio y 85px en el breakpoint de 768px (medido con `getBoundingClientRect`; `.nav-inner` mide `--nav-h − 1px`). Es la única fuente de esa altura: la usan `.nav-inner`, el menú desplegable móvil y el hero. Si cambias la barra, cámbiala solo en `--nav-h` y vuelve a medirla.
- **`scroll-padding-top: calc(var(--nav-h) - 8px)`: mejor tapar unos píxeles que dejar asomar la sección anterior.** Va en `html` y es lo que posiciona los saltos del menú; la sección queda 8px por debajo del borde superior de la barra, así que la barra tapa un poco del relleno de arriba de la sección, pero no asoma nada de la anterior y se ven enteros la etiqueta y el título. Ninguna `section` lleva `scroll-margin-top` propio (no deben sumarse). El menú móvil ya se cierra al pulsar un enlace (JS existente).
- **En móvil (≤640px) el contenido del hero va arriba y la tarjeta de aviso va justo después de la nota, con el espacio normal entre bloques del hero** (ronda 21d). `.hero-text` ya no tiene altura mínima (antes `100svh − --nav-h − 1rem`, ronda 21c y anteriores): con el contenido arriba, esa altura dejaba casi media pantalla vacía entre el precio y la tarjeta. Que la tarjeta asome al final de la primera pantalla está bien: invita a bajar. `.hero` empieza a `--nav-h + 1rem` y `.hero-text` añade `padding-top: .5rem` (hueco bajo el menú de 1,5 rem, parecido al de la insignia al titular). En escritorio no cambia nada. **En móvil el botón del hero va a todo el ancho del contenido** (`.hero-btns .btn { width: 100%; justify-content: center }`, texto y flecha centrados; el tamaño de letra y el alto no cambian; ronda 21e): se toca mejor con el pulgar y destaca más. **Subtítulo y nota del hero con `text-wrap: balance`** (como el `h1`), sin palabras sueltas: la línea del precio ("49 € + IVA, pago único.") no se parte. En móviles bajos (`max-width:640px` y `max-height:620px`) un bloque extra aprieta el espaciado del hero (insignia, margen del h1, subtítulo, nota); si tocas el texto del hero, vuelve a comprobar a 375×553, 390×664 y 412×790 que la insignia, el titular, el subtítulo, el botón y la nota se ven enteros en la primera pantalla y que no queda un hueco grande antes de la tarjeta.
- Sin dependencias nuevas y sin frameworks. JavaScript solo si es imprescindible.
- **Accesibilidad:** un solo `h1`; un `h2` por sección y `h3` dentro; `alt` en imágenes; `rel="noopener noreferrer"` en enlaces externos.

---

## 8. Decisiones pendientes (pregúntame antes de publicar lo que dependa de ellas)

- [ ] Especialista en respuesta a incidentes al que derivar cuando detecto un ataque en marcha. (Desbloquea la pregunta comentada "¿Y si detectas un ataque en marcha?", tras la pregunta 4 de 6.5.)
- [ ] Lista de informáticos de confianza para clientes que no tienen uno. (Desbloquea la pregunta comentada "¿Y si no tengo informático?", tras la pregunta 1 de 6.5.)
- [ ] Contrato de encargado del tratamiento (RGPD) y confirmación de que el servidor de Hetzner está en la UE. (Desbloquea la pregunta comentada "¿Ves los datos de mis clientes o mis correos?", tras la pregunta 6 de 6.5.)
- [ ] Alertas críticas enviadas automáticamente también al informático del cliente (plan de respaldo). Hasta que esté montado, no se promete en la web. (Desbloquea la frase de respaldo de la pregunta 4 de 6.5, "¿Eres tú solo?".)
- [ ] Qué se ofrece con más de 20 ordenadores: la web ya no dice nada al respecto. Decidir qué se responde en llamada.
- [x] Imagen para compartir rehecha (ronda 27): `public/bastion-og.jpg`, 1200×630. `og:image` y `twitter:image` apuntaban a `/og-bastion.png`, que no existía.
- [ ] **Revisar cada año las tres cifras de `#datos`** cuando salgan los informes nuevos de INCIBE, Verizon y Sophos.
- [x] **En Cal:** evento del análisis renombrado y con dirección nueva (`/analisis-completo`, ronda 21).
- [ ] **En Cal (lo hace Mario):** poner en el evento de la revisión externa que el informe llega en 2 días y poner "49 € + IVA" en la descripción de ese evento.

### Decidido

- Datos reales para "Quién soy": casi 7 años en ciberseguridad en grandes empresas. No se nombran las empresas ni se publican certificaciones.
- La web se orienta al gerente de asesorías y gestorías (rondas 12 y 14); `#datos` con tres cifras y su fuente. Titular del hero (ronda 13): "Tu oficina tiene alarma. / ¿Y tu servidor?"; subtítulo: "Si un hacker se cuela, te aviso antes de que cause un desastre." `#como-trabajo` se titula "Empieza por 49 € y sube cuando quieras."; `#por-que` es "Ya tienes informático. Yo trabajo con él." sin tabla; `#mario`, "Soy Mario." con el párrafo de los 7 años (empresas grandes → asesorías y gestorías).
- Escalera de tres pasos con nombres nuevos (ronda 11): "Revisión externa" (**49 € + IVA**, pago único, sin instalar nada (en la web: "No toco nada tuyo: lo reviso todo desde fuera"), informe en 2 días y explicación en 15 minutos; reserva sin pago, datos en una primera llamada), "Análisis completo" (**390 € + IVA**, pago único; **incluye la revisión externa**, que se descuenta si antes se hizo) y "Vigilancia continua" (**190 €/mes + IVA**). La web no ofrece ninguna garantía (ronda 24). En la escalera el IVA se dice una vez ("Precios sin IVA.").
- Análisis completo: **gratis si contrata la vigilancia en los 30 días siguientes**. Contenido completo en la sección 2.
- La sonda la instala el informático del cliente guiado por mí (si no hay informático, yo con autorización por escrito).
- El análisis completo sale gratis si contrata la vigilancia en los 30 días siguientes al informe (se descuenta entero, repartido en las tres primeras cuotas).
- La vigilancia siempre empieza por el análisis completo; no hay alta directa sin análisis.
- Vigilancia: **190 €/mes + IVA**, **hasta 20 ordenadores, servidores incluidos**, sin "desde". La web ya no dice nada de qué pasa con más de 20 ordenadores.
- Todos los precios se publican sin IVA. En la escalera de `#como-trabajo` el IVA se dice una vez ("Precios sin IVA."); en el resto, con "+ IVA". Los precios de lanzamiento o descuentos puntuales pactados en llamadas no se publican.
- **Sin permanencia** en la web. El preaviso para darse de baja va solo en el contrato y no se publica.
- **Albacete solo aparece en el pie de página (`.local-section` y `<footer>`), en el aviso legal (`/legal`) y en la dirección postal del JSON-LD.** No va en la portada, ni en titulares, ni en `title`, `description`, Open Graph, Twitter ni `keywords`.
- Los plazos de aviso de alertas críticas no se publican en la web: van en el contrato y en la llamada.
- Número limitado de clientes (el número no se publica).
- Correo: contesto el mismo día laborable. **La dirección completa solo se ve en `#contacto`; en `#mario` va como enlace en "me escribes" (mailto, asunto "Consulta desde la web"); nunca en el hero.** Se usa info@ y no mario@: una dirección genérica se puede cambiar si se llena de spam.
- La llamada de 10 minutos se retiró de la web (27/11/2026): no hay ningún enlace a cal.com/10min.
- Calendarios: revisión externa https://cal.com/mariobastion/revision-externa (hero, nav, flotante, panel de la revisión, `#mario` y CTA final); análisis completo https://cal.com/mariobastion/analisis-completo (paneles del análisis y de la vigilancia; `#contacto` ya no lo lleva). El correo (info@bastiondefensa.com) queda como alternativa discreta en el CTA final, no en el hero.
- **Probado y descartado (no volver a proponerlo):** las etiquetas "−49 € si sigues" y "gratis si sigues" entre escalones; "pago único" en negrita o en letra mono; "+ IVA" junto a cada precio de la escalera; "Sin instalar nada" bajo el precio de la revisión (ya está en su panel); el título "Tres pasos. En cada uno decides tú si sigues." y la frase "Cada paso se descuenta del siguiente." (repetían "paso" y "cada"); la pista "Pulsa cada escalón para ver qué incluye." (ahora lo dicen las flechas); en la lista de la revisión, "Un informe de una página en 2 días" (el plazo ya está en el escalón) y "Sin instalar nada" tal cual (ahora es "No toco nada de tu despacho: lo reviso todo desde fuera."); "Sin acceso a tus equipos ni a los datos de tus clientes" (nombrar los datos de sus clientes en el primer paso le hace preguntarse si en el análisis y en la vigilancia sí los veo, y esa respuesta todavía no está en la web); en la tarjeta del hero, la insignia "Alerta crítica" con punto pulsante (parecía una app y quitaba atención al botón); en `#historia`, "La sonda detecta el acceso extraño…", "No espera al lunes", "Sin tecnicismos" y usar "hacker" o "atacante" ("alguien" con "se cuela" es más cercano); el sábado "Se mueve con libertad por tu red durante el fin de semana" (pierde "tiene todo el fin de semana por delante", que es lo que inquieta, y se mezcla con el domingo); el viernes "Nadie lo ve: es fin de semana" (repetía "fin de semana" y el título de la sección); en la historia, una sección que explique qué es el ransomware (suena a manual; lo explica la historia); el lunes "…Ni acceder a nada." y "Y te piden dinero por devolvértelo." (reemplazados por "…devolverte tus archivos."); la versión intermedia "No puedes presentar los impuestos de tus clientes. Ni hacer sus nóminas. Y te piden dinero por devolverte tus archivos." (el rescate va primero y se quita "las nóminas"); el titular "Tu empresa cierra los viernes. Los ciberataques, no." y el subtítulo "Yo vigilo. Tu informático arregla. Tú duermes tranquilo." (sonaban a fórmula); el título "Tú decides hasta dónde subir."; la sección "No te vendo nada más" con la tabla "Proveedor grande / Bastión"; y la frase "como no vendo antivirus, ni equipos, ni horas de arreglos…" (defensiva y en lista de tres); los titulares "Vigilo tu servidor cuando no hay nadie." (ambiguo: ¿nadie dónde?), "Si se cuelan en tu servidor, te aviso al momento" ("al momento" lo contradice la tarjeta de aviso y promete un plazo que no se publica) cualquier titular que parta del fin de semana (el gerente no sabe que los ataques llegan entonces; eso se cuenta en `#historia`), "Si se cuelan en tu servidor, te aviso." (un condicional que el gerente descarta con "a mí no me va a pasar"), "¿Qué les dices a tus clientes si el lunes sus datos están secuestrados?" (demasiado dramático) y, en el subtítulo, "antes de que cifre los datos" (promete un resultado concreto y comprobable). Una etiqueta en el hero tipo "No sustituyo a tu informático" o "El aliado de tu informático" (lo cubren la tarjeta de aviso y `#por-que`). nombrar la sonda en la web (es proceso, abre dudas que la página no resuelve; se explica en la primera llamada); la garantía de devolución del análisis "si no encuentro nada que mejorar, te devuelvo el dinero" (su condición casi nunca se da y el cliente lo nota; no cubre su miedo real; el riesgo ya lo quita la revisión de 49 €); "Empieza por una revisión externa de 49 € + IVA." en la `description` (mejor que acabe en "fines de semana"); "Trato directo, sin comerciales." en la `description` (quien recibe el enlace ya ha hablado con Mario; se queda en el pie y en el JSON-LD); la dirección completa dentro del texto de `#mario` (ensuciaba el párrafo) y un botón que lleve a "Quién soy" (el menú ya lo hace y competiría con el botón principal); en el panel del análisis, "Si aparece algo grave, te aviso sin esperar al informe." (vigilar ya implica avisar; y prometer el aviso abre la pregunta de qué pasa después, que no está resuelta mientras no haya especialista en respuesta a incidentes ni plan de respaldo) y "sin tecnicismos" en el informe (el contraste con la lista técnica del informático ya lo dice); una mano animada simulando un clic (se ve una sola vez, en escritorio se confunde con el cursor real y no aparece con "reducir movimiento"); la nota centrada bajo el botón (en la misma columna se mezclaban tres alineaciones); la nota de los paneles en caja con borde verde (`.panel-nota`; parecía un aviso y competía con el botón); "No toco nada tuyo: la decisión es vuestra." en el panel de la vigilancia (negativa defensiva; en un servicio mensual se lee como "no hago nada"; la línea anterior ya dice que actúa el informático); la nota del hero en IBM Plex Mono (en una frase parece letra pequeña de contrato y el precio no debe parecerlo); "Despacho" como palabra para todo el nicho (muchas asesorías no la usan), la nota del hero "Te enseño lo que cualquiera ve de tu despacho desde internet." (demasiado abstracta) y el título "¿Qué ve de tu despacho alguien que quiere entrar?". En `#datos`, las etiquetas "Los datos", "Por qué a ti" y "Por qué te interesa" (la primera describe el formato; las otras repiten el "por qué" del título) y "en un formato abierto" y "en un archivo que puedes abrir con Excel" en la web (jerga o demasiado técnico; los alertas en CSV van al contrato); "El susto queda documentado en tu informe." (el lunes sin susto contrasta más a secas); "es a propósito" y "plazos acordados" (sonaban a empresa); el título "Empieza por 49 € y sigue solo si te convence." ("solo si te convence" sonaba a inseguridad; "cuando quieras" da la misma libertad con seguridad, y "sube" es la escalera); la etiqueta "Empieza aquí" del primer escalón; el botón secundario "Pide tu análisis completo" en `#contacto` (un solo botón decide mejor que dos); la etiqueta "Contacto" en `#contacto` (describía el formato); el párrafo de `#contacto` ("La revisión externa te lo dice en una página, y te la explico en 15 minutos. Son 49 € + IVA, y no toco nada tuyo." y antes "…No toco nada tuyo: lo reviso todo desde fuera."); poner el precio en el botón (largo y sin sitio para "+ IVA"); en `#mario`, el título "Soy Mario. Tu servidor lo vigilo yo.", "Ahora ese alguien soy yo" (demasiado literario) y "donde siempre hay alguien mirando" (obligaba a una pirueta para enlazar las frases); en la respuesta del antivirus, "Yo vigilo en busca de lo desconocido" (eslogan vago); en `#mario`, "Ahora hago lo mismo para empresas pequeñas, que no tienen a nadie"; las preguntas "¿Puedo contratar directamente la vigilancia?" (ya lo dicen los paneles de la vigilancia y del análisis; lo que queda pasa a "¿Cuánto cuesta?") y "¿Tocas mis sistemas o arreglas tú lo que encuentras?" (ya lo dicen "No toco nada tuyo" en los paneles y la pregunta del informático); la respuesta anterior de "¿Y si nunca pasa nada?" ("Cada mes recibes un informe con lo que se ha intentado, lo que se ha revisado y lo que conviene corregir. Que no pase nada también es el resultado."); la sección "Tu informático" (contaba lo que la página ya demuestra), "se lo comunico" (suena a empresa) y quitar "también cuando él no está" de la respuesta de la FAQ del informático (es lo que explica por qué su informático no lo cubre); "Cómo trabajo" como etiqueta de la sección y en el menú; "Tu informático instala una sonda que solo observa, guiado por mí" (demasiadas justificaciones: suenan a defensa) y "sin frenar vuestro trabajo" como única mención del análisis (ocultaba la instalación); un botón de información junto a "Con garantía" (sería un botón dentro de otro y en el móvil no funciona); la frase "en una empresa pequeña casi nunca hay nadie vigilando" (suena a reproche y repite `#historia`). La frase final anterior de `#datos`, "Lo primero que mira un atacante es lo que se ve de ti desde internet. Eso es justo lo que te enseño en la revisión externa." (repetía la idea de las puertas por tercera vez y cambiaba "hacker" por "atacante").
- Datos al darse de baja: informes + alertas en CSV en 30 días, borrado con certificado, desinstalación por su informático.
- Orden de secciones y títulos de la sección 5.
- La respuesta automática no se ofrece.
- Cargo en "Quién soy": "Fundador y analista de ciberseguridad" (así firmo los correos; nunca "ingeniero"). "Trato directo con el ingeniero" pasó a "trato directo, sin comerciales".
- Nunca toco los sistemas del cliente, salvo instalar la sonda si no tiene informático. Ni correcciones ni respuesta a incidentes.

---

## 9. Orden de trabajo

### Ronda 1 — hecha

1. ✅ Arreglos rápidos. 2. ✅ `#historia`. 3. ✅ `#vigilancia`. 4. ✅ `#por-que`. 5. ✅ `#preguntas`. 6. ✅ CTA final y botón flotante. 7. ✅ Nav. 8. ✅ Metadatos y JSON-LD. 9. ✅ Tarjeta del hero. 10. ✅ Limpieza de CSS huérfano.

### Ronda 2 — hecha (25/09/2026)

1. ✅ Frase falsa "el sistema sigue siendo tuyo" — solo aparecía una vez, en la intro de `#por-que`. Sustituida por el texto correcto de la sección 2. Confirmado por grep en todo el archivo que no queda ninguna variante.
2. ✅ `#chequeo`: paso 01 reescrito ("tu informático instala la sonda, guiado por mí"), nuevo bloque "Qué incluye" (6 puntos con marca de verificación) y línea destacada del descuento.
3. ✅ `#historia`: columna "Con Bastión" con el texto definitivo — "me salta la alerta" y "Sábado, antes de las 10:00".
4. ✅ `#vigilancia`: bloque de precio destacado y línea de plazos de aviso de alertas críticas.
5. ✅ `#por-que`: tabla ampliada a 5 filas (con quién hablas, permanencia, si te vas, qué pagas, aviso de alerta crítica) y bloque "¿Y si solo eres tú?" con el texto definitivo (número limitado de empresas).
6. ✅ `#preguntas`: 1, 2, 4, 5, 7, 10, 14 actualizadas; 11 y 13 con respuesta nueva (ya no dependen de datos); 12 añadida ("¿Qué pasa con mis datos si lo dejo?"). Las preguntas 6, 8 y 9 siguen comentadas con TODO, tal como pedía la tarea.
7. ✅ `#contacto` y hero: botón "Prefiero una llamada de 10 minutos" y el secundario del hero apuntan a `https://cal.com/mariobastion/10min` (con `target="_blank" rel="noopener noreferrer"`). Añadido "Sin permanencia." al texto del CTA y "Te contesto el mismo día laborable." debajo de los botones.
8. ✅ Revisión final: sin verbos prohibidos de la regla 12 en todo el archivo (grep limpio), sin precio por equipo adicional ni número máximo de clientes (regla 13), todos los `target="_blank"` llevan `rel="noopener noreferrer"`, y los plazos mencionados en toda la página coinciden con los únicos autorizados en la sección 2. Los bloques nuevos usan `max-width`, `flex-wrap` o `overflow-x:auto` según corresponda para no desbordar a 375px — revisado por cálculo de anchos, sin navegador headless disponible en esta máquina para captura visual real.

Tras cada paso: validado contra `http://127.0.0.1:4321` (el build formal sigue bloqueado por el proceso root, ver sección 1).

### Ronda 3 — hecha (28/09/2026): nuevos precios

1. ✅ Primera actualización de precios y condiciones en `#chequeo`, `#vigilancia`, la FAQ 1 y la meta description (los precios vigentes están en la sección 2 y en "Decidido"; los anteriores se han borrado de este archivo).
2. ✅ Creado el bloque de precio unificado `.price-block` (cifra grande en mono + "+ IVA" pequeño + línea de qué incluye), usado igual en `#chequeo` y `#vigilancia`. Orden final (rectificado el 28/09/2026): título → frase corta (`.section-desc`) → bloque de precio → tarjetas → resto. En `#vigilancia` se añadió `.section-desc` nueva ("La sonda se queda y sigo vigilando tu red todos los días del año.") que antes no existía. Sustituye a los antiguos `.precio-chip` (chequeo) y `.precio-tag`/`.precio-detalle` (vigilancia), eliminados.
3. ✅ Añadidas las reglas de copy 14 y 15 (precios siempre "+ IVA", precio lo primero con bloque unificado; descuentos puntuales de llamadas nunca se publican).
4. ✅ Revisado que ninguna cifra de precio antigua quedara suelta (grep limpio).
5. ⏳ No pude confirmar visualmente el responsive a 375px (sigue sin haber navegador headless en esta máquina); revisado por diseño: el bloque no usa `flex` ni `white-space: nowrap`, así que el texto envuelve con normalidad y no puede desbordar horizontalmente.

### Ronda 4 — hecha (28/09/2026): rediseño de `.price-block`

1. ✅ `.price-block` rediseñado como franja horizontal en `var(--navy)`, a lo ancho del contenedor, bordes redondeados, sin sombra ni hover. Layout en dos columnas con flexbox: `.price-left` (cifra en blanco + `.price-vat` pequeño) y `.price-right` (texto de qué incluye en blanco con opacidad reducida). En móvil (≤640px) pasa a columna vertical: cifra arriba, texto debajo. Mismo bloque en `#chequeo` y `#vigilancia`.
2. ✅ El fondo blanco con borde del diseño anterior queda descartado — ya no se parece a las tarjetas `.svc-card`, que era justo el objetivo.
3. ✅ **Rectificado el mismo día:** la caja ya no se extiende a todo el ancho del contenedor — `max-width: 560px`, igual que la frase corta de arriba, para que quede alineada con ella.
4. ✅ **Rectificado otra vez:** el layout ya no es en dos columnas en escritorio (se veía apretado en `#vigilancia`, con dos líneas de texto en muy poco ancho). Ahora es columna siempre, en escritorio y en móvil: cifra arriba, texto de qué incluye debajo. Se quitó el `flex-direction: row` de escritorio y su media query de excepción para móvil, que ya no hace falta.

### Ronda 5 — hecha (22/10/2026): nuevos precios y condiciones, y ubicación

1. ✅ `#chequeo`: bloque de precio con **390 € + IVA** y *"Gratis si contratas la vigilancia en los 30 días siguientes."*; eliminada la línea de descuento duplicada (`.incluye-descuento`, HTML y CSS).
2. ✅ `#vigilancia`: bloque de precio con **190 €/mes + IVA** (sin "desde"), *"Hasta 20 equipos, servidores incluidos."* y *"Sin permanencia."*
3. ✅ FAQ 1 (¿Cuánto cuesta?) y FAQ 7 (permanencia) adaptadas; el preaviso de baja ya no se publica. La FAQ 2 no mencionaba precios ni límites y se dejó igual.
4. ✅ Metadatos: `title`, `description` (y con ella Open Graph y Twitter), `keywords` y JSON-LD adaptados a precio y ubicación nuevos. No había campos de precio en el JSON-LD y no se han añadido.
5. ✅ Ubicación: quitado "Albacete" del badge del hero, del `title`, de la `description`, de `keywords` y de `areaServed`; "Quién soy" añade *"Trabajo en remoto con empresas de toda España."* (regla 16).
6. ✅ Búsqueda final sin restos de los precios, límites ni plazos de preaviso anteriores en `index.astro`, `legal.astro` ni `public/`.

### Ronda 6 — hecha (22/10/2026): fuera los plazos de aviso de la web

1. ✅ `#vigilancia`: eliminado el párrafo de plazos (`.plazos-aviso`, HTML y CSS). La sección termina en las tres tarjetas.
2. ✅ FAQ 5: quitado "antes de las 10:00"; el resto de la respuesta no cambia.
3. ✅ Metadatos y JSON-LD: revisados, no contenían plazos. `#historia` y la tarjeta "Ejemplo de aviso" del hero no se tocan (regla 17).
4. Se mantiene "te aviso en los plazos acordados" (`.porque-objecion` y FAQ 4): no da ningún plazo concreto y remite al contrato.

### Ronda 7 — hecha (27/11/2026): Revisión externa y garantía

1. ✅ Nueva sección `#revision` (49 € + IVA, botón a cal.com/revision-externa) entre hero y `#chequeo`; `#chequeo` pasa a etiqueta "Desde dentro".
2. ✅ Garantía del chequeo en su bloque de precio y en `#contacto`. En `#contacto` no existía la frase "te lo digo igual", así que se añadió la garantía al texto existente. No había ninguna otra promesa de devolución (las "garantías" de `/legal` son del RGPD).
3. ✅ FAQ "¿Cuánto cuesta?" con el texto nuevo. Búsqueda de precios antiguos (900, 500 €, 390 €/mes, 290, desde 190, 2 servidores, 10 puestos, preaviso): sin restos. El JSON-LD no tiene ofertas con precio, no se añadió la revisión.

### Ronda 8 — hecha (27/11/2026): la revisión externa como puerta de entrada

1. ✅ Hero con un solo botón "Pide tu revisión externa"; nav "Pide tu revisión"; flotante con `aria-label` "Pide tu revisión externa". Los tres → revision-externa.
2. ✅ `#chequeo`: botón "Pide tu Chequeo de 14 días" al final. `#contacto`: texto nuevo, principal = revisión, secundario = chequeo, mailto con asunto "Consulta desde la web".
3. ✅ Enlaces a cal.com/10min eliminados: estaban en el hero (secundario) y en `#contacto`. Búsqueda en `src/` y `public/`: no queda ninguno.

### Ronda 9 — hecha (27/11/2026): orden y menú

1. ✅ Menú: "La revisión" → `#revision` como primer enlace. Estimado por cálculo (no hay navegador): a 961px el menú cabe con unos 40px de margen; no se ha podido medir en pantalla.
2. ✅ Orden: hero → historia → revision → chequeo → vigilancia → por qué → mario → preguntas → contacto, con fondos alternos (revision blanco, chequeo `--sky-warm`).
3. ✅ Hero: la nota pasa a "Sin instalar nada. Te la explico en 15 minutos.", debajo del botón, pequeña, sin borde lateral (`.hero-sub` con más margen inferior).
4. ✅ FAQ "¿Cuánto cuesta?": empieza con "Cada paso se descuenta del siguiente."
5. ✅ Corregidas en este archivo la cabecera, el punto 9 de la sección 4 y la garantía de 6.0a.

### Ronda 9b — hecha (28/11/2026): titular y nota del hero

1. ✅ Titular en dos líneas (una frase por línea), `text-wrap: balance` y espacios de no separación. Tamaños: 4vw en escritorio (≥961px) y 1.85rem en móvil (≤640px). Calculado con el ancho real de la tipografía, sin navegador.
2. ✅ Nota bajo el botón: "En 15 minutos te explico lo que cualquiera ve de tu empresa desde internet." (`#revision` y `#contacto` conservan su "Sin instalar nada"). *(28/11/2026: la nota pasó a "Te enseño lo que cualquiera ve de tu empresa desde internet.")*

### Ronda 10 — hecha (27/11/2026): `#por-que` y fotos

1. ✅ `#por-que`: eliminado el bloque "¿Y si solo eres tú?" y su CSS (`.porque-objecion`, su regla móvil y el margen inferior de la tabla, que ya no hace falta). La FAQ 4 queda igual.
2. ✅ 6.4 y 6.8 describen el código real: foto en `#mario`; en la tarjeta del hero sigue la "M".

### Ronda 11 — hecha (28/11/2026): sección "Cómo trabajo", nombres nuevos y menú (prompt `prompt_ronda10_como_trabajo.md`)

1. ✅ Nueva `#como-trabajo` (escalera de tres pestañas con panel, flechas, teclado, enlaces directos y animación de entrada) justo después de `#historia`. Eliminadas `#revision`, `#chequeo` y `#vigilancia` y todo su CSS (`.price-*`, `.incluye-*`, `.chequeo-cta`, `.svc-*`, `.revision`, `.vigilancia`).
2. ✅ Menú: "Cómo trabajo" · "Quién soy" · "Preguntas" · botón "Pide tu revisión" (igual en móvil).
3. ✅ Nombres nuevos: FAQ 1 y 2, botón secundario de `#contacto`, `description`, `keywords`, JSON-LD, pie (`.local-section`) y `/legal` (apartado 2: "prepararte el análisis completo o la vigilancia continua").
4. ✅ Hero: ya estaba hecho (titular en dos líneas y nota nueva), no se tocó.
5. Nota: esta ronda se llamaba "Ronda 10" en su prompt, pero esa numeración ya estaba usada (`#por-que` y fotos); se registra como Ronda 11.

### Ronda 12 — hecha (28/11/2026): la web habla al gerente de despachos y gestorías (prompt `prompt_ronda12_despachos.md`)

Solo textos; sin cambios de diseño, CSS, JS, enlaces, precios ni orden.

1. ✅ Metadatos: `title`, `description`, `keywords`, JSON-LD `description` y `serviceType` (sección 6.7).
2. ✅ Hero: insignia "Para despachos y gestorías" y nota "…de tu despacho desde internet." (titular, subtítulo y tarjeta sin tocar).
3. ✅ `#historia`: descripción "…en tu despacho…", Lunes 8:00 de ambas columnas (las horas no cambian).
4. ✅ `#como-trabajo`: listas de los paneles de la revisión (4 puntos) y del análisis (5), y cuarto punto de la vigilancia.
5. ✅ `#contacto`: `h2` y párrafo nuevos. Pie: "despachos, gestorías y PYMEs". TODO de la pregunta de datos: "¿Ves los datos de mis clientes o mis correos?" (sigue sin publicar).
6. ✅ Reglas 18 (la regla del gerente) y 19 ("despacho" en vez de "empresa"). Comprobado: "empresa" solo queda en el titular, `#mario` y la FAQ 4.

### Ronda 12b — hecha (28/11/2026): tarjeta "Ejemplo de aviso" del hero

1. ✅ Etiqueta "Ejemplo: así te aviso un sábado" (siempre visible) y `aria-label` "Ejemplo de aviso: alguien ha entrado en tu servidor".
2. ✅ Quitada la insignia "Alerta crítica" con su punto pulsante y todo su CSS (`.aviso-badge`, `.aviso-dot`, `@keyframes avisoPulse` y su regla de `prefers-reduced-motion`) y el token `--coral-line`, que ya no se usaba.
3. El resto de la tarjeta (remitente, "Para ti y tu informático", "Sáb 08:40", titular y pasos) no cambia.

### Ronda 12c — hecha (28/11/2026): botón del panel de la vigilancia

1. ✅ Botón del panel de la vigilancia: "Pide tu análisis completo" → cal.com/analisis-completo (antes "Empieza por la revisión externa"), para no contradecir la nota "Sin permanencia. Se empieza siempre por el análisis completo." La nota no cambia.

### Ronda 12d — hecha (28/11/2026): frase de "sin acceso" de la revisión externa

1. ✅ "Sin acceso a tus equipos ni a los datos de tus clientes." pasa a "No toco nada de tu despacho: lo reviso todo desde fuera." en el cuarto punto del panel de la revisión y en el párrafo de `#contacto`.

### Ronda 13 — hecha (29/11/2026): que la web suene a persona (prompt `prompt_ronda13_voz.md`)

Solo textos y la sección `#por-que`; sin tocar precios, enlaces, botones ni orden.

1. ✅ Hero: titular "Tu oficina tiene alarma. / ¿Y tu servidor?" y subtítulo nuevo (el titular es un contraste que acaba en pregunta y que el gerente contesta con una imagen que ya conoce, la alarma del local; el fin de semana lo cuentan la tarjeta de aviso y `#historia`, no el hero). Tamaños del `h1` sin cambios (comprobados por cálculo). Comentario del CSS actualizado.
2. ✅ `#como-trabajo`: `h2` "Empieza por 49 € y sigue solo si te convence."
3. ✅ `#por-que`: sección nueva "Tu informático" sin tabla; CSS de la tabla eliminado.
4. ✅ `#mario`: título y párrafo nuevos.
5. ✅ FAQ 3: solo el antivirus.
6. ✅ Cargo "analista de ciberseguridad" (cargo y `alt` de la foto en `#mario`) y "trato directo, sin comerciales" en la `description`, la `description` del JSON-LD y el pie. Búsqueda de "ingenier": no aparecía en ningún otro sitio de `index.astro`, `legal.astro` ni `public/`.
7. ✅ Regla 20 (la prueba del café) y regla 19 con nuevas excepciones.

### Ronda 13b — hecha (29/11/2026): subtítulo del hero

1. ✅ `.hero-sub`: "Si alguien se cuela, te aviso antes de que cause un desastre." (antes: "Vigilo tu servidor y tus ordenadores. Si alguien se cuela, os aviso a ti y a tu informático antes de que cause un desastre."). Nada más cambia.

### Ronda 13c — hecha (29/11/2026): tamaño del titular del hero

1. ✅ El `h1` vuelve a `clamp(2.2rem, 5vw, 3.4rem)` en todas las anchuras: quitados el `h1 { font-size: clamp(2.2rem, 4vw, 3.4rem) }` de ≥961px, el `1.85rem` de ≤640px y el de móviles bajos (que conserva solo `margin-bottom: 1rem`). En móvil queda a 2,2rem (35,2 px), antes 1,85rem. Medido por cálculo con la tipografía real; no se ha podido ver en navegador.

### Ronda 13d — hecha (29/11/2026): una palabra del titular

1. ✅ `h1`: "Tu despacho tiene alarma." pasa a "Tu oficina tiene alarma." (la 2ª línea no cambia). Más corta (~398 px en móvil frente a 452), así que los tamaños de la ronda 13c no cambian: sigue repartiéndose en "Tu oficina / tiene alarma." en móvil y en 961–1366 px, y cabe en una línea a 768 px. Medido por cálculo, no en navegador.

### Ronda 14 — hecha (29/11/2026): asesorías y gestorías, puertas abiertas y `#datos` (prompt `prompt_ronda14_asesorias_datos.md`)

1. ✅ Nicho: insignia "Para asesorías y gestorías"; `title`, `description` ("…los ordenadores de tu asesoría…"), `keywords` (+"ciberseguridad para asesorías"), JSON-LD (`description` y `serviceType`) y pie.
2. ✅ Hero: subtítulo "Si un hacker se cuela, …" y nota "Te enseño qué puertas tienes abiertas en internet."
3. ✅ Sección nueva `#datos` (tres cifras con fuente enlazada) entre el hero y `#historia`, con su CSS `/* DATOS */`.
4. ✅ "Despacho" fuera del cuerpo (panel de la revisión, `#historia`, panel de la vigilancia, `#contacto`). Solo queda en `keywords`.
5. ✅ Fondos reordenados: datos `--sky-warm` · historia blanco · como-trabajo `--sky-warm` · por qué blanco; `.panel-nota` pasa a blanco.
6. ✅ Reglas 19 (nueva) y 21 (cifras exactas con fuente).

### Ronda 14b — hecha (29/11/2026): etiqueta y frase de `#datos`

1. ✅ Etiqueta "Esto también va contigo" (antes "Los datos") y frase "Porque un hacker no elige por tamaño: rastrea internet buscando puertas abiertas y entra por la primera que encuentra." Nada más cambia.

### Ronda 14c — hecha (29/11/2026): cierre y orden de las cifras de `#datos`

1. ✅ `.datos-cierre`: "En la revisión externa te enseño qué puertas tienes abiertas tú." (enlace a `#revision` como antes).
2. ✅ Tarjetas en el orden 88 % (Verizon) · +26 % (INCIBE) · "Casi 9 de cada 10" (Sophos). Textos y fuentes sin cambios.

### Ronda 15 — hecha (29/11/2026): textos de `#historia`

1. ✅ Frase de debajo del título y cinco textos de las columnas (Viernes y Domingo de "Sin vigilancia"; Viernes, Sábado y Domingo de "Con Bastión"). Horas, título, diseño y columnas sin cambios; lo ejecuta el informático (regla 12) y no hay plazos nuevos (regla 17).

### Ronda 15b — hecha (29/11/2026): peso de la primera frase de `#historia`

1. ✅ Frase de debajo del título en dos líneas: "A las 21:47 se cuela alguien." en negrita, `--text-dark`, con la hora en mono y coral (`<time>`), y debajo el resto con el estilo normal. Textos sin cambios.

### Ronda 15c — hecha (29/11/2026): paso del sábado de `#historia`

1. ✅ Columna "Sin vigilancia", sábado: "Se mueve a sus anchas por tu red. Tiene todo el fin de semana por delante." (antes "con calma"). Nada más cambia.

### Ronda 15d — hecha (29/11/2026): paso del viernes de `#historia`

1. ✅ Columna "Sin vigilancia", viernes 21:47: "Se cuela por un acceso remoto mal cerrado. Nadie se entera." Nada más cambia.

### Ronda 14d — hecha (29/11/2026): textos de las tarjetas de `#datos`

1. ✅ Los tres `.dato-texto` empiezan en minúscula y continúan la cifra. Cifras, fuentes y orden sin cambios.

### Ronda 15e — hecha (29/11/2026): lunes de la columna "Sin vigilancia"

1. ✅ Lunes 8:00: "Te piden dinero por devolverte tus archivos. Y no puedes presentar los impuestos de tus clientes." (el rescate primero). Nada más cambia.

### Ronda 16 — hecha (29/11/2026): "Precios" en vez de "Cómo trabajo"

1. ✅ Etiqueta de la sección y enlace del menú (escritorio y móvil): "Precios". Motivo: el gerente busca qué ofreces y cuánto cuesta, y "Empieza por 49 €" es un argumento que conviene que vea desde el menú. El `id` sigue siendo `#como-trabajo` y las anclas de los escalones no cambian.

### Ronda 16b — hecha (29/11/2026): la garantía junto al botón del análisis

1. ✅ Panel del análisis: el quinto punto de la lista pasa a "Si contratas la vigilancia en los 30 días siguientes, te sale gratis." y el recuadro a "Garantía: si no encuentro nada que mejorar, te devuelvo el dinero." (justo encima del botón). Nada más cambia.

### Ronda 16c — hecha (29/11/2026): tres frases de los paneles de `#como-trabajo`

1. ✅ Análisis, 2.º punto: "Lo que pasa dentro de tu red, con una sonda que instala tu informático."
2. ✅ Vigilancia, 2.º punto: "Si un hacker se cuela, os aviso a ti y a tu informático con lo que hay que hacer."
3. ✅ Vigilancia, 3.er punto: "No toco nada tuyo: la decisión es vuestra."

### Ronda 16d — hecha (29/11/2026): tercer punto del panel del análisis

1. ✅ "Qué corregir primero, en una reunión contigo y otra con él." (antes "Qué corregir y en qué orden, explicado a ti y a tu informático."). Nada más cambia.

### Ronda 17 — hecha (29/11/2026): fuera la sección "Tu informático"

1. ✅ `#por-que` eliminada con su CSS; ningún enlace apuntaba a ella.
2. ✅ Pregunta nueva en `#preguntas`, justo después de "¿Cuánto cuesta?": "¿Esto no lo hace ya mi informático?". Ahora hay 8 preguntas visibles; renumerada la lista de 6.5 y las referencias de la sección 8.
3. ✅ Fondos: datos `--sky-warm` · historia blanco · precios `--sky-warm` · mario `--navy` · preguntas blanco · contacto `--sky-warm` (sin dos seguidas iguales; no hizo falta tocar ningún fondo).

### Ronda 17b — hecha (29/11/2026): preguntas frecuentes, menos y en otro orden

1. ✅ Quitadas "¿Puedo contratar directamente la vigilancia?" y "¿Tocas mis sistemas o arreglas tú lo que encuentras?". Quedan 6 visibles, en el orden de 6.5.
2. ✅ "¿Cuánto cuesta?": nuevo final (la vigilancia siempre empieza por el análisis). "¿Y si nunca pasa nada?": respuesta de la alarma.
3. ✅ Las tres preguntas con TODO siguen comentadas, junto a la pregunta relacionada: sin informático tras la 1, ataque en marcha tras la 4, datos tras la 6. Referencias de la sección 8 actualizadas.

### Ronda 18 — hecha (29/11/2026): tres textos de "Quién soy"

1. ✅ Cargo: "Fundador y analista de ciberseguridad". Párrafo: "…Ahora ese alguien soy yo, para empresas como la tuya. Si me escribes, te contesto yo." Botón: "Mi perfil en LinkedIn" (enlace, atributos y estilo sin cambios).

### Ronda 18b — hecha (29/11/2026): respuesta del antivirus

1. ✅ FAQ "¿Esto no lo hace ya mi antivirus?": "El antivirus es la cerradura: intenta que no entre nada. Yo soy la alarma: si alguien se cuela, te aviso."

### Ronda 18c — hecha (29/11/2026): párrafo de "Quién soy" en dos

1. ✅ El texto de `#mario` se reparte en dos `<p>` (los textos no cambian): "…para empresas como la tuya." y "Si me escribes, te contesto yo."

### Ronda 18d — hecha (29/11/2026): botón principal en "Quién soy"

1. ✅ `#mario`: botón "Pide tu revisión externa" (principal) antes del de LinkedIn (secundario), en una fila en escritorio y centrados en ≤960 px.

### Ronda 18e — hecha (29/11/2026): título y primer párrafo de "Quién soy"

1. ✅ `h2` "Soy Mario." y primer párrafo "Llevo casi 7 años vigilando redes de empresas grandes. Ahora hago lo mismo para asesorías y gestorías." (resto de `#mario` sin cambios).

### Ronda 19 — hecha (29/11/2026): `#contacto` más corto

1. ✅ Etiqueta "El primer paso" (antes "Contacto").
2. ✅ Eliminado el párrafo de debajo del título (que una versión previa de esta ronda había reescrito con el precio); el título queda directo sobre los botones y el margen del `h2` pasa a 2 rem. Título, botones y línea del correo sin cambios.

### Ronda 19b — hecha (29/11/2026): un solo botón en `#contacto`

1. ✅ Quitado el botón secundario "Pide tu análisis completo" de `#contacto`; queda solo "Pide tu revisión externa", centrado. Etiqueta, título y línea del correo sin cambios.

### Ronda 19c — hecha (29/11/2026): etiqueta del primer escalón

1. ✅ `.empieza`: "Primer paso" (antes "Empieza aquí"). Se añadió `white-space: nowrap`: a 320 px la etiqueta mide ~82 px frente a ~78 de ancho útil y se partía en dos líneas (el texto anterior, más largo, también).

### Ronda 19d — hecha (29/11/2026): título de la sección de precios

1. ✅ `h2` de `#como-trabajo`: "Empieza por 49 € y sube cuando quieras." (antes "…y sigue solo si te convence."). La frase de debajo y la nota "Precios sin IVA." no cambian. Por cálculo, en móvil se reparte en dos líneas sin palabras sueltas ("Empieza por 49 € y sube / cuando quieras." a 360–375 px; "…y / sube cuando quieras." a 320 px).

### Ronda 20 — hecha (29/11/2026): repaso general de voz

1. ✅ FAQ "¿Eres tú solo?", "¿Esto no lo hace ya mi informático?" ("que no entre nadie") y "¿Tengo permanencia?" (sin la frase del formato abierto).
2. ✅ "equipos" → "ordenadores" en el panel de la vigilancia, en "¿Cuánto cuesta?" y en el pie. En `legal.astro` (apartado 2: "Los datos de los equipos de una empresa que recoge la sonda…") no se ha tocado: es texto legal y lo decide Mario.
3. ✅ `#historia`, lunes de "Con Bastión": "Trabajas con normalidad."

### Ronda 20b — hecha (29/11/2026): alineación de los cuatro momentos de `#historia`

1. ✅ En escritorio (>960 px) las dos columnas comparten filas con subgrid (ver 6.1). Textos, colores y diseño sin cambios; ≤960 px, igual que antes.

### Ronda 21 — hecha (29/11/2026): nueva dirección de la reserva del análisis

1. ✅ `https://cal.com/mariobastion/30min` → `https://cal.com/mariobastion/analisis-completo` en los botones "Pide tu análisis completo" de los paneles del análisis y de la vigilancia (2 sitios, todos en `index.astro`; no aparecía en `legal.astro` ni en `public/`). Mismos atributos (`target="_blank"`, `rel="noopener noreferrer"`). Los textos históricos de este archivo se han actualizado a la dirección nueva.

### Ronda 21b — hecha (30/11/2026): precio de la revisión en el hero

1. ✅ `.hero-note`: segunda línea "49 € + IVA, pago único." (`.hero-note-precio`, `display:block`, peso 500, `--text-dark`, `white-space: nowrap`). El resto del hero sin cambios.

### Ronda 21c — hecha (30/11/2026): hero con líneas equilibradas y contenido arriba en móvil

1. ✅ `.hero-sub` y `.hero-note` con `text-wrap: balance` (antes "desastre." quedaba sola en escritorio e "internet." en móvil). La línea del precio no se parte.
2. ✅ ≤640 px: `.hero-text` con el contenido arriba (`justify-content: flex-start`, `padding-top: .5rem`) y la misma altura mínima. Textos sin cambios.

### Ronda 21d — hecha (30/11/2026): hero en móvil sin hueco antes de la tarjeta

1. ✅ ≤640 px: quitada la altura mínima de `.hero-text` (y su `display:flex`/centrado); la tarjeta de aviso va justo después de la nota. Escritorio y textos sin cambios. No había altura mínima propia en el bloque de móviles bajos.

### Ronda 21e — hecha (30/11/2026): botón del hero a todo el ancho en móvil

1. ✅ ≤640 px: el botón "Pide tu revisión externa" del hero ocupa todo el ancho, con texto y flecha centrados. Escritorio y textos sin cambios.

### Ronda 21f — hecha (30/11/2026): contraste de la nota del hero

1. ✅ `.hero-note`: primera línea en `--text` (antes `--text-light`, ~2,4:1). La línea del precio sigue en `--text-dark` y peso 500.

### Ronda 21g — hecha (30/11/2026): contraste de la etiqueta de la tarjeta de aviso

1. ✅ `.aviso-caption` en `--text` (antes `--text-light`). Nada más cambia.

### Ronda 21h — hecha (01/12/2026): letra de la nota del hero

1. ✅ `.hero-note`: de IBM Plex Mono a Plus Jakarta Sans, .9rem (.85rem en móviles bajos), sin espaciado extra; la línea del precio en peso 600. Textos y colores sin cambios; la etiqueta de la tarjeta de aviso sigue en mono.

### Ronda 22 — hecha (01/12/2026): contraste del teal y de los grises claros; botón flotante

1. ✅ `.btn-primary` en `--teal-dark` (hover `--teal`); texto pequeño en teal sobre fondo claro a `--teal-dark`; `--text-light` sobre fondo claro a `--text` (pie, fuentes de `#datos`, línea del correo). Regla en la sección 7.
2. ✅ Botón flotante solo en móvil, con texto y fondo `--teal-dark`, que aparece al pasar el botón del hero y se esconde ante otros botones y las preguntas.

### Ronda 24 — hecha (04/12/2026): análisis completo sin sonda y sin garantía

1. ✅ Panel del análisis: "Lo que pasa dentro de tu red." (sin la sonda). "sonda" ya no aparece en el texto visible (la FAQ "¿Eres tú solo?" ya no la nombraba; tampoco `#historia`).
2. ✅ TODO de "¿Ves los datos…?": respuesta prevista "Vigilo la actividad y la configuración de los equipos, no el contenido de tus documentos ni de tus correos."
3. ✅ Fuera "Con garantía" bajo el precio y la nota de la garantía del panel del análisis. Sin "garantía", "devuelvo" ni "devolución" en `index.astro` (meta, JSON-LD y comentarios incluidos).
4. Regla nueva en la sección 1: revisar toda la página tras cada cambio y avisar de lo que deja de cuadrar.

### Ronda 24b — hecha (04/12/2026): lista del panel del análisis completo

1. ✅ Lista del panel del análisis sustituida entera por los cinco puntos nuevos (6.0). Título, precio, nota del IVA, botón, pestañas y flechas sin cambios. Pendiente de decisión de Mario: lo que choca con el escalón ("14 días" / "Por dentro y por fuera"), la frase "te sale gratis" que salió con la lista antigua y el punto del correo (ver respuesta de la ronda).

### Ronda 24c — hecha (04/12/2026): panel de la vigilancia

1. ✅ Quitada "No toco nada tuyo: la decisión es vuestra." El cambio de "Hasta 20 ordenadores, servidores incluidos." por "Todos tus ordenadores y servidores, hasta 20." se deshizo a petición de Mario: queda "Hasta 20 ordenadores, servidores incluidos." El resto del panel no cambia.

### Ronda 24d — hecha (04/12/2026): nota del panel de la vigilancia

1. ✅ Nota: "Sin permanencia. Empezamos siempre por el análisis completo, para comprobar que no se ha colado nadie." Quitado "Sin permanencia" de debajo del precio de la vigilancia: bajo los precios ya no hay etiquetas.

### Ronda 24e — hecha (04/12/2026): nota del panel de la vigilancia bajo el botón

1. ✅ Panel de la vigilancia: sin caja; debajo del botón y centrado, "Empezamos siempre por el análisis, para comprobar que no se ha colado nadie." y "Sin permanencia." (más oscuro, peso 600), con el estilo de la nota del hero. "Sin permanencia" ya no estaba bajo el precio (ronda 24d).
2. Pendiente: el panel de la revisión sigue con su nota en caja ("Si después haces el análisis completo, te descuento los 49 €."), a la espera de Mario. El del análisis no tiene nota.

### Ronda 24f — hecha (04/12/2026): notas de los paneles alineadas a la izquierda

1. ✅ Nota de la vigilancia alineada a la izquierda, con el borde del botón.
2. ✅ Nota de la revisión externa: sin caja, debajo del botón, a la izquierda y en el estilo normal ("Si después haces el análisis completo, te descuento los 49 €."). Misma separación (.7 rem) en los dos paneles; el del análisis sigue sin nota.

### Ronda 24g — hecha (04/12/2026): ancho de las notas de los paneles

1. ✅ `.panel-pie` pasa de `text-wrap: balance` a `text-wrap: pretty`: las notas de la revisión y la vigilancia ocupan el ancho de su botón (sin repartir las líneas a la fuerza) y evitan una palabra sola al final. Textos y nota del hero sin cambios. La lista de pendientes del 04/12 queda aparcada.

### Ronda 24h — hecha (04/12/2026): respuesta del antivirus

1. ✅ FAQ "¿Esto no lo hace ya mi antivirus?": quitado "igualmente" ("…si alguien se cuela, te aviso.").

### Ronda 25 — hecha (04/12/2026): el correo en "Quién soy"

1. ✅ Segundo párrafo de `#mario`: "Si me escribes, te contesto yo." con "me escribes" como enlace mailto a info@ (asunto "Consulta desde la web"), subrayado en `--teal-light`. Sustituye a una primera versión de esta ronda que ponía la dirección completa en el texto. Botones sin cambios.

### Ronda 26 — hecha (04/12/2026): que se vea que los pasos se pulsan

1. ✅ Línea fija con icono de mano encima de las columnas: "Pulsa en cada paso para ver qué incluye."
2. ✅ Pulsación única de la columna del análisis al terminar la subida; nada con "reducir movimiento".
3. Cursor de mano y efecto al pasar el ratón: ya existían.

### Ronda 26b — hecha (04/12/2026): lista del panel del análisis

1. ✅ Quitada "Si aparece algo grave, te aviso sin esperar al informe." y "Un informe sin tecnicismos para ti…" pasa a "Un informe para ti y una lista técnica para tu informático, con qué arreglar primero." El resto de la lista no cambia (quedan 4 puntos).

### Ronda 27 — hecha (04/12/2026): imagen para compartir

1. ✅ `public/bastion-og.jpg` sustituida por la nueva (1200×630; la anterior era 1200×634 y está en git, commit `def7267`).
2. ✅ `og:image` y `twitter:image` a `/bastion-og.jpg` (antes apuntaban a `/og-bastion.png`, que no existía) y añadidos `og:image:width`, `og:image:height` y `og:image:alt`. Títulos y descripciones de Open Graph y Twitter coinciden con `title` y `description` (los reutilizan). No queda ninguna otra imagen og en el proyecto.

### Ronda 27b — hecha (04/12/2026): etiquetas de Twitter

1. ✅ Las etiquetas `twitter:*` usan `name=` (lo que recomienda X/Twitter) en vez de `property=`. Contenido sin cambios.
2. ✅ Añadido `twitter:image:alt` con el mismo texto que `og:image:alt`.

### Ronda 27c — hecha (04/12/2026): imagen para compartir, segunda versión

1. ✅ `public/bastion-og.jpg` sustituida otra vez (1200×630): solo logo, `h1` y radar. La primera versión de la ronda 27 queda borrada (no estaba en git).

### Ronda 27d — hecha (04/12/2026): `description` sin "Trato directo"

1. ✅ `description` (y con ella `og:description` y `twitter:description`): "Vigilo el servidor y los ordenadores de tu asesoría, también los fines de semana." JSON-LD y pie sin cambios.

### Ronda 27e — hecha (04/12/2026): `description` más corta

1. ✅ `description` (y `og:description` / `twitter:description`): "Vigilo el servidor y los ordenadores de tu asesoría, también los fines de semana." Sin "Empieza por…" ni precio.

### Auditoría (28/09/2026): cambios de Mario en VS Code sin comunicar

Mario avisó de que había tocado el código directamente en VS Code. Comparé todo `index.astro` frase por frase contra lo que este archivo documentaba y encontré 3 discrepancias reales (el resto del contenido citado textualmente en este documento seguía coincidiendo). Las tres eran retoques de estilo/tono, no cambios de negocio, así que actualicé este documento para que refleje el código (no al revés):

1. `#chequeo`, paso 01: el texto se acortó — ya no dice "sonda **que solo observa**" ni "**No cambia nada ni** afecta". Queda: *"Tu informático instala una sonda, guiado por mí. No afecta a vuestra forma de trabajar."*
2. `#chequeo`, línea del descuento: cambió de "te descuento el chequeo en las tres primeras cuotas" a *"el chequeo te sale gratis: te lo descuento de tus tres primeras cuotas"* (mismo significado, más directo). Esta discrepancia en realidad venía ya desde la Ronda 3 y se me había pasado corregirla en su momento.
3. `#historia`, descripción bajo el título: se acortó, quitando ", con y sin alguien vigilando." Queda: *"Esto es lo que puede pasar en tu empresa un fin de semana cualquiera."*

No toqué el código en esta auditoría, solo la documentación.

---

## 10. Legal (`/legal`)

- **Cookies y analítica:** la web no usa ninguna (confirmado revisando `index.astro` y `legal.astro` el 28/09/2026: sin scripts de terceros, sin `document.cookie`, sin analítica). El aviso legal dice esto explícitamente en su apartado 3. **Si algún día se añade cualquier cosa que use cookies o analítica** (Google Analytics, un chat en vivo, un píxel de anuncios...), avisa a Mario antes de publicarlo: hace falta un aviso de cookies y hay que actualizar la política.
- **Si se añade otro proveedor que trate datos personales** (formulario propio, chat, herramienta de analítica, CRM...), hay que añadirlo a la lista "Con quién los comparto" del apartado 2 de `/legal`.
- **Proveedores confirmados** (28/09/2026, ya rellenados en `/legal`, apartado 2, "Con quién los comparto"): correo con **Proton AG (Suiza)**; hosting con **Cloudflare, Inc. (EE. UU.)**, plan gratuito de Cloudflare Pages para sitios estáticos.
- **Domicilio** (ya resuelto y publicado): Calle Filipinas, 2, 2ºD, C.P. 02005, Albacete (Albacete), España.
- **NIF:** 48261177R — no tocar, ya estaba correcto en el archivo.
- **Fuentes autoalojadas** (28/09/2026): Plus Jakarta Sans (variable, un solo `.woff2` con `font-weight: 400 800`) e IBM Plex Mono (400 y 500) se sirven desde `public/fonts/` vía `@font-face`, en `index.astro` y `legal.astro`. Ya no hay enlaces a `fonts.googleapis.com` ni `fonts.gstatic.com` en ninguna de las dos páginas.
