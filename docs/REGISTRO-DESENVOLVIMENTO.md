# Registro de desenvolvimento — GriffoWork

## 2026-12-08 — Resiliência do agente de classificação de cidades

### Contexto
Foram analisadas falhas históricas do agente `city_classification`: chamadas ao DeepSeek Flash registraram `ETIMEDOUT` após aproximadamente 12 segundos. A execução usava `maxProviderAttempts: 1`, desativando o failover existente no roteador de IA.

### Diagnóstico
- O DeepSeek Flash permanece definido como provedor principal de `city_classification` em `src/lib/ai-router/registry.ts`.
- O agente em `src/lib/city-jobs/city-agent.server.ts` fixava uma única tentativa e orçamento de 15 segundos.
- O roteador já implementa cadeia de provedores, timeout rígido por tentativa, verificação de chaves ativas e filtro de residência de dados.
- O primeiro suplente na cadeia do DeepSeek é Claude. O roteador só o utilizará se houver credencial ativa, permissão de residência de dados e orçamento disponível.
- Os erros HTTP 503 do Gemini observados no teste administrativo são falhas de chamada individual e não demonstram, isoladamente, falha do roteador em produção.

### Alterações integradas no PR #141
- Manter DeepSeek Flash como primário.
- Permitir até duas tentativas para `city_classification`, habilitando o primeiro suplente permitido pelo roteador.
- Elevar o orçamento da chamada de 15.000 ms para 27.000 ms, para comportar duas tentativas com piso de 12.000 ms e reserva de overhead.
- Alterar a condição de início dos lotes para reservar 30 segundos do prazo de 50 segundos da rota cron, evitando iniciar trabalho sem tempo para concluir.
- Preservar validação JSON, persistência de aliases, regras de residência de dados e configuração de credenciais.

### Rastreabilidade
- Repositório: `SPTOXI/griffo`
- Pull Request: https://github.com/SPTOXI/griffo/pull/141
- Branch: `fix/city-agent-deepseek-fallback`
- Commit inicial da implementação: `c2622aa1356891ac04336d5e42ae717c320abdb1`
- Commit validado no CI: `377441a01ee3e78959dd61b1d60bb55ed8f0bbb5`
- Commit de integração na `main`: `96fa16de9ee78478bf821ce08b7c19c531e81994`
- Arquivo funcional alterado: `src/lib/city-jobs/city-agent.server.ts`

### Validação e implantação
- Workflow **Verificações (tipos, lint, testes)**, execução #258 / run `48077785395`, no commit `377441a`: concluído com sucesso. Checagem de tipos, lint e suíte de testes aprovados.
- PR #141 integrado à `main` por squash em 2026-12-09; merge commit `96fa16de9ee78478bf821ce08b7c19c531e81994`.
- Vercel reconheceu o commit de integração como deployment de produção: `dpl_WYHkd1FMvWNTFMSZWbNLA8xCCcdR`. No momento desta atualização, o estado ainda era `BUILDING`; publicação efetiva não está confirmada.
- Após a implantação, verificar uma execução real do cron e os registros `AiLog` para confirmar provedor primário, eventual failover, latência, status e resultado. A aprovação de CI não comprova execução real do suplente.
- Nenhuma tabela, dado, credencial ou variável de ambiente foi alterada nesta intervenção.
