# AGENTS.md: OrionPay Merchant Settlement

Instruções para qualquer agente de IA (Claude, GPT/Codex, Gemini e outros) e para pessoas novas no projeto. É a fonte única: `CLAUDE.md` e `GEMINI.md` só apontam para cá.

Job **Spring Batch** de liquidação: a cada minuto (`app.settlement.cron`, padrão `0 * * * * ?`) lê as parcelas vencidas em `ops.settlement_entry` cuja venda a bandeira já liquidou (`MATCHED` na conciliação do interchange; ADR 0004, `app.settlement.require-brand-settlement`), credita o líquido de cada uma no saldo do lojista (`accounting.*`) e marca a parcela como `PAID`. Não tem API de negócio (a porta 8088 é só do Spring Boot). Java 21, Spring Boot 3.5, JDBC puro, PostgreSQL.

## Regras que protegem o saldo

Este job movimenta o saldo de todos os lojistas. A decisão de modelo está no [ADR 0001 do merchant-service](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/docs/adr/0001-saldo-do-lojista-e-dinheiro-liberado.md): **o saldo é só dinheiro liberado**, e este job é o único que credita a parcela paga.

- **Uma parcela por vez**: o reader devolve `settlement_entry.id`; cada parcela é creditada e marcada `PAID` sozinha. A venda só fica `is_fully_settled` quando não resta parcela em aberto.
- **Trava antes de creditar**: `SELECT ... FOR UPDATE` na parcela, só se `SCHEDULED`. A antecipação do merchant-service trava a mesma linha; quem chega depois encontra o status mudado.
- **Partida dobrada** (ADR 0003): o crédito no lojista vai no mesmo journal que a contrapartida em `HOUSE_SETTLEMENT` (lado D, `reference_key` com sufixo `:HOUSE_SETTLEMENT`). Sem ela a trigger `trg_journal_balanced` rejeita o journal no COMMIT.
- **Um crédito por parcela**: `ledger_entry.correlation_id` = id da parcela e `reference_key = 'CREDIT:<id da parcela>'`. O índice único parcial em `reference_key` impede o segundo crédito; consulte-o antes de inserir.
- **Schema pertence ao merchant-service** (Flyway): ver "Regras compartilhadas" no fim deste arquivo.

## Build e testes

- **JDK 21 obrigatório** (`JAVA_HOME`); com JDK mais novo o Lombok quebra.
- Testes: `./mvnw test`. Na primeira execução o Maven precisa de internet para baixar o provider do Surefire.
- **Docker ativo**: `SettlementJobIntegrationTest` roda o job real contra Postgres (Testcontainers). O schema mínimo do teste está em `src/test/resources/schema-settlement-test.sql`; mantenha-o alinhado com as colunas que o código usa.
- `ApplicationTests` sobe o contexto contra o banco local (`localhost:5432/orion_payments`). Rode com `-Dapp.settlement.cron=-` para o agendador não disparar o job contra a base local.
- `context/orionpay-database.sql` é um retrato antigo do schema (abril/2026), sem `reference_key`. A fonte é o banco e as migrations do merchant-service (`src/main/resources/db/migration`).

## Como entregar uma mudança

1. **Teste vermelho primeiro**: reproduza o problema no `SettlementJobIntegrationTest` (ou num teste novo com Postgres) e confirme que falha antes de corrigir.
2. Uma **branch por correção**, a partir de `develop` (`fix/<id>-<assunto>`, `docs/<assunto>`).
3. Commits em português, no formato `tipo(escopo): descrição (IDs)`, com o porquê no corpo.
4. **PR para `develop`** com Summary, Evidence (antes/depois) e Merge Danger, mais um comentário com os pontos para revisão.
5. **Merge commit** (`gh pr merge --merge`) e **a branch fica**: o histórico de branches é mantido de propósito.
6. Pendências e o que já foi feito: [`docs/BACKLOG.md`](docs/BACKLOG.md) (IDs `STL-*`). Itens que tocam o schema ou o saldo como um todo ficam no backlog do merchant-service (`DB-*`).

## Deploy

A ordem é a da seção "Banco de dados" do `AGENTS.md` do merchant-service (link em "Regras compartilhadas"): o Flyway de lá cria o que este job usa (`reference_key`, partidas dobradas), então ele sobe antes ou junto. Para a liberação após a liquidação (ADR 0004), suba junto com o `orionpay-interchange-visa`: sem ele processando a liquidação da bandeira nenhuma parcela é paga. `SETTLEMENT_REQUIRE_BRAND_SETTLEMENT=false` volta ao pagamento só pela data.

<!-- regras-compartilhadas:inicio. Gerado a partir de orionpay-merchant-service/docs/agents/regras-compartilhadas.md por tools/agents/sync_regras_compartilhadas.py; não edite aqui. -->
## Regras compartilhadas (fonte: orionpay-merchant-service)

As regras de dinheiro, do razão e do schema valem para todos os serviços e ficam num lugar só, o repositório
`orionpay-merchant-service`. **Não copie o texto delas para cá: aponte.** Uma cópia envelhece sem ninguém perceber.
Na máquina, os repositórios são irmãos (`../orionpay-merchant-service/`); fora dela, use os links do GitHub.

- **Fluxo que move dinheiro** (autorização, saque, antecipação, liquidação, estorno, saldo, razão): skill
  `orionpay-specialist`, em [GitHub](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/.claude/skills/orionpay-specialist/SKILL.md)
  ou `../orionpay-merchant-service/.claude/skills/orionpay-specialist/SKILL.md`.
- **Testes** (criar, corrigir, provar um bug): skill `orionpay-tester`, em
  [GitHub](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/.claude/skills/orionpay-tester/SKILL.md)
  ou `../orionpay-merchant-service/.claude/skills/orionpay-tester/SKILL.md`.
- **Decisões de modelo** ([`docs/adr/`](https://github.com/franciscoaraujo/orionpay-merchant-service/tree/main/docs/adr)):
  - 0001: o saldo do lojista é só dinheiro liberado.
  - 0002: dinheiro só sai pelo saque; os saques presos por timeout são do `orionpay-merchant-payout`.
  - 0003: todo journal novo é partida dobrada (contrapartida numa conta da casa).
  - 0004: a parcela só é liberada depois que a bandeira liquida a venda e a conciliação casa.
- **Schema** (`core`, `ops`, `accounting`, `audit`): é do merchant-service, versionado com Flyway em
  `src/main/resources/db/migration`. Mudança nesses schemas é uma migration nova num PR de lá; os outros serviços só leem e gravam neles (schema próprio de um
  serviço, como o `visa_interchange`, fica no repositório dele).
- **Ordem de deploy e backlog transversal** (`DB-*`, `FIN-*`, `SEC-*`): seção "Banco de dados" do
  [`AGENTS.md`](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/AGENTS.md) e
  [`docs/BACKLOG.md`](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/docs/BACKLOG.md) do merchant-service.
- **Mudou uma regra destas?** O PR é no merchant-service; depois, `python -I tools/agents/sync_regras_compartilhadas.py`
  de lá atualiza este bloco em todos os serviços.
<!-- regras-compartilhadas:fim -->
