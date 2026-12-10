# Software Factory en Elektra

Idea (10 dic 2026): crear una **software factory agéntica** en Elektra para dar seguimiento a todos los issues: que las incidencias y quejas entren, se conviertan en trabajo priorizado, agentes construyan la solución, humanos revisen y el monitoreo cierre el ciclo.

Relacionado: [[Plataforma de inventario con IA]], [[Roadmap]], [[Proyectos]]

---

## Diagramas de referencia

### 1. Software factory circa 2022
![[Pasted image 20261210110800.png]]
El ciclo clásico: usuarios mandan quejas y feature requests → CEO / PMs / ingenieros → "stuff to do" (Jira, Linear, issue tracker como máquina de estados) → alguien construye (testing automático + manual) → pull request (CI/CD, unit tests, static scanning, security checks, un humano prueba y revisa) → rollout a producción → usuarios. El "loop #1" es construir ↔ PR.

### 2. The agentic software factory
![[Pasted image 20261210110801.png]]
Mismo ciclo, pero **un agente construye la cosa** (orchestration → harness → sandbox → model, con testing automático y testing agéntico tipo computer use). Se agrega **monitoring** en producción que genera **incidents** y los regresa a la cola de trabajo. La revisión humana del PR se mantiene.

### 3. Everything is context engineering
![[Pasted image 20261210110802.png]]
Context engineering como el conjunto que contiene RAG, prompt engineering, state/history y memory; structured outputs se traslapa parcialmente. La calidad del agente depende de qué contexto recibe.

### 4. Centralized AI-native forge
![[Pasted image 20261210110803.png]]
Centralizar toda la construcción de software en un solo lugar: product specs, prompts, plans, designs, sessions y diffs (+/-) convergen en la misma "forja".

### 5. Capas: control plane, harness, dev environment, infra
![[Pasted image 20261210110804.png]]
- **Control plane** (buy or build): despachar trabajo, colaborar en sesiones y planes, automatización y scheduling, review (forge), permisos / auditoría / gobernanza / gasto, compounding engineering.
- **Harness** (buy: Claude, Codex, Amp, Devin, Factory, Cursor… o build): agente, tools, skills, memoria, compactación, testing, MCP, auth.
- **Dev environment**: dependencias, servicios internos, preview environments, pets vs cattle. *"No good abstraction, massive friction if not customer-owned."*
- **Infra / VMs / sandboxes** (buy or build): VMs, contenedores, Kubernetes, snapshots, warm pools.

### 6. Stack de 8 capas + gobernanza
![[Pasted image 20261210110805.png]]
01 Models · 02 Compute · 03 Routing · 04 Integrations (GitHub/GitLab, CI, Jira, incident tooling, MCP) · 05 Agent harness (skills, hooks, subagents, memoria) · 06 Orchestration (workstreams, automations, sessions) · 07 Surfaces (Slack/Teams, IDE, CLI, web, API) · **08 Yours** (tus repos, skills, automatizaciones, quality gates). Gobernanza transversal: SSO y roles, aprobaciones, audit trail, telemetría (OTEL), costo por equipo.

---

## Crítica (mentor)

**El hueco.** Los diagramas son sobre *construir* software (PR → CI → prod). "Trackear todos los issues" es solo la caja de *stuff to do*. Un issue tracker solo no es una fábrica; la fábrica es el loop completo. ¿Qué parte del loop me toca a mí?

1. **Empezar con un loop, no con 8 capas.** El governance stack (SSO, auditoría, costo por equipo) es lo que venden las plataformas. En Elektra eso muere en compras y revisiones de seguridad. Elegir un flujo doloroso (p. ej. incidente → ticket triado → PR propuesto por un agente) y demostrar que ahorra horas.
2. **El dev environment es el verdadero bloqueo.** Sistemas legacy de retail (POS, SAP, inventario de tienda) son difíciles de correr y probar para un agente. Si el agente no puede reproducir el bug, la fábrica se detiene en el paso uno.
3. **Comprar, no construir, el harness.** Claude Code o similar está bien. Mi valor está en el pegamento del control plane y el contexto de Elektra (skills, conocimiento de repos, quality gates) = capa 08 "Yours".
4. **¿Quién aprueba?** La revisión humana se vuelve el cuello de botella cuando los agentes producen PRs rápido. ¿Quién revisa y con qué estándar?

## Preguntas abiertas
- [ ] ¿Es para mi equipo o para toda la organización?
- [ ] ¿Qué tracker usa Elektra hoy (Jira, Azure DevOps, otro)?
- [ ] ¿Qué issues: bugs de código, operación de tiendas, o inventario (como el agente de traslados)?
- [ ] Con esas respuestas: one-pager de propuesta con alcance de piloto.
