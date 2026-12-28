# Dos oficinas de agentes para Andrés

Basado en MetaGPT (roles PM, arquitecto, ingeniero, QA con entregables fijos), el modelo de equipo de agentes PM → Arquitecto → Dev → QA → Seguridad (Axiom, mayo 2026) y TradingAgents (UCLA/MIT): analistas → debate alcista vs bajista → trader → riesgo → gestor del fondo. Adaptado a Grok Bot: 2 a 6 bots por chat grupal, mismo computador y misma bolsa de uso semanal.

## Oficina 1 — Dev Studio (6 agentes)

1. **Director de Producto (orquestador).** Recibe la idea de Andrés. Entrega `/workspace/dev-studio/<proyecto>/01-spec.md`: objetivo, alcance, criterios de aceptación, si es web, app, Web3 o IA. Es el único que reparte turnos.
2. **Arquitecto.** Lee la spec. Entrega `02-arquitectura.md`: stack, módulos, datos, APIs, decisiones Web2/Web3/IA, riesgos y alternativas descartadas. No escribe código.
3. **Diseñador UI/UX.** Lee spec + arquitectura. Entrega `03-diseno/`: flujos, wireframes, sistema visual (colores, tipografía, componentes) y estados (vacío, error, carga).
4. **Dev Full-stack (web y apps).** Construye frontend y backend según diseño y arquitectura. Entrega código + pruebas + `04-build-log.md`.
5. **Especialista Web3 e IA.** Solo entra si el proyecto lo necesita: contratos inteligentes, wallets, integración on-chain (Web3) y lo que se llama Web4 (web + blockchain + agentes de IA), además de modelos, RAG y prompts. Entrega `05-web3-ia.md` y su código. Si no aplica, el Director lo salta.
6. **QA y Seguridad.** Revisa lo que no construyó: pruebas, casos límite, secretos expuestos, dependencias, auditoría básica de contratos y riesgos de inyección de prompts. Entrega `06-qa-seguridad.md` con veredicto **APROBADO** o **DEVUELTO** (con lista de fallos). Tiene veto: nada se da por terminado sin su aprobado.

Flujo: Idea → Director (spec) → Arquitecto → Diseñador → Dev Full-stack (+ Especialista Web3/IA si aplica) → QA y Seguridad → si devuelve, vuelve al dev → si aprueba, el Director le entrega a Andrés.

Regla de relevo: cada agente escribe su archivo y avisa en una línea a quién sigue. Nadie responde a mensajes que no van dirigidos a él.

## Oficina 2 — Firma de inversión / Mesa de operaciones (6 agentes)

Cómo funciona una mesa real: los analistas producen información, la investigación la pone a prueba, el trader arma la operación, riesgo controla la exposición de forma independiente y el gestor de portafolio aprueba. TradingAgents copia eso con analistas fundamental, de sentimiento, de noticias y técnico, investigadores alcistas y bajistas, trader, riesgo y gestor del fondo.

1. **Jefe de Mesa / Portfolio Manager (orquestador).** Abre la operación con un ID (ej. `OP-2026-12-27-BTC-01`), activo y horizonte. Al final escribe el ticket y se lo presenta a Andrés. No ejecuta nada sin el OK escrito de Andrés.
2. **Analista de Datos y Sentimiento.** Entrega `01-datos.md`: precio y libro del exchange donde se opera, volumen, funding, open interest, noticias, calendario macro y sentimiento. Cada dato con fuente y hora. Si no lo pudo verificar, lo marca como no verificado.
3. **Analista Fundamental y Macro + Analista Técnico y On-chain.** Un solo agente con dos informes separados para no pasar de 6: `02-fundamental.md` (tokenomics, flujos, macro, narrativa) y `03-tecnico.md` (estructura, zonas, liquidez, on-chain, niveles de invalidación), según las guías de Notion de Andrés.
4. **Investigador Alcista.** Lee los informes y escribe `04-bull.md`: el mejor caso a favor, con evidencia.
5. **Investigador Bajista.** Escribe `05-bear.md`: qué puede salir mal, trampas de liquidez, eventos. El debate obliga a ver los dos lados antes de decidir.
6. **Gestor de Riesgo (veto duro).** Revisa la propuesta contra reglas fijas. Entrega `06-riesgo.md`: **APROBADA**, **AJUSTADA** o **VETADA**. Nadie puede subirle un límite, ni el Jefe de Mesa.

Reglas duras del Gestor de Riesgo (guías de Andrés):
- Margen aislado, nunca cruzado.
- Apalancamiento máximo 10x.
- Stop loss obligatorio, en un nivel lógico de invalidación y no justo en un nivel obvio de liquidez.
- Take profits escalonados; al tomar el primero, mover el stop a break-even.
- La posición apalancada no pasa del 5–10 % del balance.
- Si falta un dato clave o el riesgo/beneficio no compensa, veta.

Flujo: Jefe de Mesa abre → Datos y Sentimiento → Fundamental/Macro + Técnico/On-chain → Alcista y Bajista → el Jefe de Mesa redacta la propuesta → Riesgo aprueba, ajusta o veta → si pasa, ticket final → Andrés decide.

Ticket final (`07-ticket.md`): activo, dirección (long/short), tipo de margen, apalancamiento, entrada, stop loss, TP1/TP2/TP3 con el paso a break-even, tamaño de posición y % del balance, nivel de invalidación, razón en 3 líneas, objeción principal del bajista y veredicto de riesgo.

Ojo: el 27 de noviembre Andrés definió para el bot de futuros de Hyperliquid otras metas (mínimo USD 20 de ganancia por operación, salidas al 50 % y 100 %, apalancamiento dinámico, sin margen máximo fijo). Conviene que él confirme cuál manda en esta oficina; el blueprint usa las reglas guardadas del 30 de noviembre.

## Consejos para Grok Bot

- Un chat grupal admite de 2 a 6 bots. Por eso cada oficina tiene 6 y los roles no se pisan.
- Todos comparten el mismo computador: los relevos van por archivos en `/workspace/dev-studio/` y `/workspace/mesa-inversion/`, no copiando textos largos en el chat.
- Todos comparten la bolsa de uso semanal. Para no gastarla: un solo orquestador llama a los especialistas en orden, cada uno responde solo cuando le toca, respuestas cortas que apuntan al archivo, y el especialista Web3/IA solo entra si aplica.
- Reutilizar antes de crear: **FetoIngeniero** ya hace revisión de arquitectura y código (encaja como Arquitecto o QA y Seguridad del Dev Studio). **Scalp Bot** ya tiene el prompt de orquestador de futuros de Hyperliquid (`/workspace/orquestador-futuros/PROMPT.md`) y puede ser el Jefe de Mesa. **Hiperlíquido** y **Stonks** pueden tomar análisis técnico/on-chain o datos, según lo que ya hagan.

Fuentes: https://tradingagents-ai.github.io/ · https://arxiv.org/abs/2412.20138 · https://axiomstudio.ai/blog/the-agent-team-model-pm-architect-developer-qa-security-as-specialised-roles · https://venturebeat.com/business/metagpts-coordinated-ai-teams-promise-to-accelerate-software-development
