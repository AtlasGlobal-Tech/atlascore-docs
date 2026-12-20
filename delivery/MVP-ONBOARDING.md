# MVP operacional — acesso e captação
**20 dezembro 2026 · Release de onboarding em produção web, ainda sem ativação dos serviços de identidade, CRM ou financeiro.**

## 1. Evidências de entrega
| Superfície | Main publicado | Acesso |
|---|---|---|
| DePiX.Center | [PR #3](https://github.com/GenesisAlpha/depix-frontend/pull/3), `6b59c7b` | [Acesso](https://depix.center/acesso/) |
| PagarPix.org | [PR #4](https://github.com/GenesisAlpha/pagarpix-platform/pull/4), `aa35994` | [Acesso](https://pagarpix.org/acesso/) |
| AtlasWallet.org | [PR #5](https://github.com/AtlasGlobal-Tech/atlaswallet-core/pull/5), `fb7e7cc` | [Acesso](https://atlaswallet.org/acesso/) |
| Pacote transversal | [Console PR #6](https://github.com/AtlasGlobal-Tech/atlascore-console/pull/6), `237033d` | `packages/mvp-onboarding/` (repo privado) |

Sete checks de CI aprovados antes do merge; três builds e suites locais aprovados, incluindo nove casos novos do BFF reproduzidos nos produtos. Vercel READY com aliases de produção; páginas de acesso verificadas nos três domínios. Todas mostram indisponibilidade de identidade e atendimento, sem recolher credenciais ou contactos. Não confundir aprovação do código com homologação de integração. O dashboard atual permanece demonstração. Nenhuma alteração ao Engine nem aos ativos de marca/motion neste incremento.

## 2. Fronteiras
- Atlas ID: candidato MVP com Supabase Auth dedicado; escolha da organização/IdP e configuração real pendentes. Identidade comum, sessões por origem com cookie HttpOnly/Secure/SameSite Strict de até 30 minutos, sem tokens no browser JS. Sem SSO entre domínios, refresh ou recuperação de senha nesta revisão. Não é ainda autenticação do Command Center nem entitlement financeiro.
- Acesso aos produtos: pedido pendente por aplicação; a migração candidata aplica RLS por titular. Sem aprovação automática, carteira real ou vínculo financeiro.
- AtlasDesk: destino comercial previsto, reaproveitando o webhook assinado nativo; origem/organização separada por marca. BFF fixa produto e destino, segredo apenas servidor, preserva idempotência da submissão e requer autorização de contacto. Não equivale a consentimento de marketing.
- Engine: integração e homologação financeira independentes. Sandbox/read-only não implica sandbox do provedor real.
- Governança: decisões e contratos transversais aqui; código/runbook técnico nas repos privadas; ativos oficiais em communications; operações privadas no repositório operations; conhecimento curado em knowledge/GBrain; CRM é sistema de registo de leads e atendimento. Não duplicar segredos, dados de clientes ou configurações privadas neste repo.

## 3. Gate de ativação comercial
1. Escolher IdP/organização e provisionar identidade dedicada sem misturar bases existentes; aplicar migração; definir domínio remetente/SMTP e verificação de email. Registo público permanece desativado até verificação de entrega, política de privacidade e controlo de abuso. Validar acesso com utilizador autorizado, perda de sessão e isolamento; completar recuperação de senha antes de abertura geral.
2. Confirmar domínio HTTPS do AtlasDesk, criar organizações/sources separadas para as três marcas e configurar segredos diretamente em runtime. A inspeção mostrou apenas uma organização existente e nenhuma source inbound; não encaminhar leads para organização alheia. Validar entrega e dedup por submissão sintética identificada; revisar retenção, privacidade e proteção contra abuso antes de recolher dados reais.
3. Ativar os serviços por marca via configuração privada, publicar a revisão e validar no domínio. Não ativar campanhas ou automação outbound até haver fontes, responsáveis, consentimento/base aplicável e pipeline operacional.
4. Integrar a área autenticada com memberships/roles e depois os endpoints do Engine através de BFF isolado, conforme contratos e gates em [MVP-PRODUCTION](MVP-PRODUCTION.md); nunca enviar chaves de provider ao frontend. O operador deve verificar revisão, health, routing e limites com o trabalho Hermes antes de ativar operações financeiras autorizadas.

## 4. Critério de conclusão
**Comercial:** pedido real de acesso verificado, lead entregue uma única vez ao CRM da marca correta, equipa capaz de tratar a solicitação; não apenas formulário publicado. **Financeiro:** gate separado de homologação autorizado pelo proprietário. Nenhuma moeda/fundo real foi movimentado por este release.

## 20 dezembro — Atlas ID provisionado e ligado
O proprietário criou e aprovou uma organização Supabase exclusiva AtlasCore e o projeto `AtlasCore-db` (São Paulo). A escolha do serviço de identidade para MVP deixa de estar pendente. A base é transversal para identidade e pedidos; dados aplicacionais não financeiros poderão viver em schemas segregados, sem mover bases de outros produtos existentes. Engine PostgreSQL, livros contabilísticos e routing, AtlasDesk CRM e GBrain mantêm armazenamento e responsabilidades próprias. Apenas a tabela de pedidos foi implantada neste incremento; schemas adicionais, memberships, roles e gestão administrativa são próximos trabalhos, não entregas.
- Migrações `20261220213415_atlas_id_product_access_requests_v1` e `20261220213541_atlas_restrict_rls_event_trigger_execute` aplicadas. RLS forçada, acesso anónimo negado e autenticado limitado à leitura/criação do próprio pedido pendente, sem alteração ou aprovação. Teste transacional com dois utilizadores sintéticos (rollback total) verificou isolamento e bloqueio de escalada. Zero utilizadores/pedidos persistidos. Checks Supabase security/performance/health completos, zero issues encontrados após restringir EXECUTE do event trigger padrão.
- Vercel Production: as três marcas usam a mesma URL de identidade e chave publishable, sem service role. Publicação preservou as revisões de motion aprovadas. Domínios [DePiX](https://depix.center/acesso/), [PagarPix](https://pagarpix.org/acesso/), [AtlasWallet](https://atlaswallet.org/acesso/) apresentam login Atlas ID; status HTTPS de cada um confirmou `configured:true,signup:false,financialEnabled:false`.
- **Limite:** login pronto no frontend, mas não há utilizador real criado e não há validação de login ponta a ponta. Registo público pela BFF desativado; configurar e verificar também o controlo de signup no Auth do Supabase, confirmação de e-mail, redirects e SMTP personalizado antes de abrir. CRM permanece desativado, área app demonstrativa, não há permissões financeiras. Auth/SMTP não estão configurados pelo conector de DB. Recuperação, SSO e acesso real ao Command Center permanecem gates separados.
