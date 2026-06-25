# Contexto Compactado — Sesión Recurso

---

## Objetivo del repositorio
Plantillas de agentes y proyectos para OpenCode, organizadas en `Agentes/` (genéricos) y `Proyectos/` (10 dominios específicos).

## Decisiones arquitectónicas

### Agentes
- **Orchestrator**: primary, temp 0.0, steps 50. Orquesta ciclo completo. Tiene `task` para invocar subagentes, `edit:deny` (no codea directamente).
- **Planner**: subagent, temp 0.1, steps 5. Solo lectura. Planes priorizados con 🔴🟡🟢.
- **Dev**: subagent, temp 0.1, steps 25. **Políglota** — detecta lenguaje del proyecto o se le especifica. Único con `edit:allow` + `question:deny`.
- **Designer**: subagent, temp 0.4, steps 10. Diseña estructuras, NO implementa. `edit:deny`.
- **Tester**: subagent, temp 0.1, steps 15. Tests + verificación + reportes.
- **Documenter**: subagent, temp 0.3, steps 10. Documentación técnica.

### Proyectos (10)
Cada proyecto: `AGENTS.md` + `design.md` + `agents/` (6) + `skills/` (4 skills en carpetas propias).

### Reglas vs Skills
- **AGENTS.md**: siempre en contexto, para reglas esenciales del proyecto
- **Skills (SKILL.md)**: bajo demanda, cargados solo cuando se necesitan via tool `skill`

### Persistencia entre sesiones
- Estado: `.opencode/tasks/status.json`
- Planes: `.opencode/plans/`
- Contexto: `AGENTS.md` (leído automáticamente al iniciar opencode)

## Stack técnico
- Repositorio en H:\ (Windows compartido con WSL): `/mnt/h/recurso/`
- GitHub: `https://github.com/Kronik83/recurso`
- Token para push (no persistir): usar GITHUB_TOKEN o URL con credenciales
- OpenCode config: `~/.config/opencode/opencode.jsonc` (actualmente solo schema, necesita agent config)

## Pendientes
- Renombrar `skill1`-`skill4` en proyectos 03, 04, 05, 06, 09, 10 con nombres descriptivos
- Agregar `.gitignore`
- Verificar frontmatter YAML en todos los skills
- Configurar `opencode.jsonc` con agentes
