
---

## 4️⃣ Arquivo `docs/architecture.md` (arquitetura)

Abra `docs/architecture.md` e cole:

```markdown
# Arquitetura do Laboratório

O ambiente é composto por três containers principais:

- MySQL: banco de dados do Zabbix
- Zabbix Server: core de monitoramento
- Zabbix Web: interface de acesso

Fluxo:
Zabbix Agent → Zabbix Server → MySQL → Zabbix Web
