# AtlasCore Experience V1.0 — release visual pública

**Data:** 2026-12-20. **Estado:** apresentação pública em produção (Vercel); serviços financeiros e identidade continuam em preparação/sandbox.

## Artefactos verificados

| Produto | Domínio oficial | Repositório / main | Estado |
|---|---|---|---|
| DePiX.Center | https://depix.center/ | [11a290d](https://github.com/GenesisAlpha/depix-frontend/commit/11a290d781a81a8f115a2108ba24fa85b7d2f850) | READY production |
| AtlasWallet | https://atlaswallet.org/ | [5d8d7bd](https://github.com/AtlasGlobal-Tech/atlaswallet-core/commit/5d8d7bd699e49c02ab3b207a14ad9fe24679855f) | READY production |
| PagarPix | https://pagarpix.org/ | [8d2f400](https://github.com/GenesisAlpha/pagarpix-platform/commit/8d2f400fd43c1cc21a98436b6e532884ca275b05) | READY production |

Cada produto tem landing (/), login (/login/), registo (/registo/), recuperação (/recuperar/) e dashboard (/app/). A apresentação anterior DePiX e AtlasWallet permanece no código como legacy.html. Os três domínios foram abertos no navegador, incluindo as quatro interfaces de cada produto. Os três builds locais passaram 18 testes no total (8/7/3). A simulação DePiX de R$50 foi confirmada no navegador e no histórico local; AtlasWallet Enviar e PagarPix Nova cobrança abriram avisos explícitos de indisponibilidade. Não se efetuou nenhuma operação financeira real.

## Direção visual
DePiX: turquesa/titânio, conversor em vidro escuro. AtlasWallet: azul/ciano, carteira e painéis escuros. PagarPix: esmeralda/titânio, autenticação marfim e workspace empresarial claro. Cada hero usa arte 3D pré-renderizada original derivada da respetiva maquete, WebP local, motion CSS/Canvas e bordas reativas inspiradas nos efeitos Magic Bento e SpotlightCard. Tipografia Inter local. Mantida a arquitetura estática por compatibilidade com os projetos existentes; não se adicionou React, Remotion ou HyperFrames a esta release. Não se mediu uma percentagem de fidelidade pixel-a-pixel; layout responsivo implementado, revisão visual desktop efetuada.

## Limites e integração
- Nenhum cadastro, login, recuperação, armazenamento de credenciais, conexão de carteira, consulta de saldos, pagamento, link PIX real, QR financeiro ou conversão live.
- Campos demonstrativos de autenticação desabilitados; a experiência é noindex nesta fase.
- DePiX utiliza centavos inteiros e histórico apenas em memória. Os outros produtos mostram estados vazios, não métricas inventadas.
- Os domínios oficiais reutilizam os projetos Vercel existentes; sem alteração DNS, infraestrutura ou credenciais. A publicação AtlasWallet foi efetuada por upload do mesmo código fonte testado (sem ligação Git automática; a tentativa com metadata Git foi bloqueada pela configuração de colaboração da equipa).
- Para a próxima etapa: Atlas ID e permissões tenant-scoped; BFF e contratos AtlasCore; onboarding de merchants e CRM; homologação de cobranças/PixGo/Eulen e conectores de wallet separadamente.
- Rollback: utilizar a versão de produção anterior no projeto Vercel ou reverter o commit de apresentação; não executar alterações de banco, engine ou providers.

Esta entrega não muda os gates financeiros ou a classificação de segurança dos produtos.

## Referência de marca V0.1 (2026-12-20)
A direção ratificou as maquetes e emblemas como baseline criativa V0.1. Os sete originais estão arquivados, sem alteração, no [pacote privado e versionado](https://github.com/AtlasGlobal-Tech/atlascore-communications/tree/5920278a58e8078da72548cb3449cdb32be6b7d4/brand/products/v0.1); os SVG/WebP efetivamente publicados também estão arquivados no mesmo pacote, com referência aos commits acima. Consultar [governança de marca](../governance/BRAND.md). Motion em desenvolvimento pelo DOT é uma evolução separada, sem alteração desta publicação.
