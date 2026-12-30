# A empresa

Você (Alex) decide. A **Diretoria** (`/empresa`) recebe o pedido, aciona os setores e devolve uma resposta só.

| Setor | Agente | Cuida de |
|---|---|---|
| Comercial | `comercial` | Leads, funil, visitas, propostas, reservas |
| Marketing | `marketing` | Campanhas, anúncios, posts, vídeos, SEO |
| Relações com Investidores | `investidores` | Cotas, SPE, simulações, one-pagers |
| Financeiro | `financeiro` | Pagamentos, comissões, caixa, relatórios |
| Jurídico | `juridico` | Contratos, distrato, incorporação, LGPD |
| Pesquisa de Mercado | `pesquisa` | Concorrência, preço/m², bairros |
| Engenharia e Obras | `engenharia` | Cronograma, custos, áreas, dossiê Dorsal |
| Hospedagem | `hospedagem` | Diárias, ocupação, limpeza, repasse |
| Pessoas e Parcerias | `parcerias` | Corretores, imobiliárias, treinamento |
| Secretaria | `secretaria` | Agenda, e-mail, WhatsApp, pendências |
| Tecnologia | `tecnologia` | Site, banco, integrações, segurança |
| Auditoria | `auditoria` | Confere números e materiais antes de sair |

Apoio técnico, vindo do ECC: `typescript-reviewer` e `security-reviewer`.

## Como usar

- `/empresa preparar a divulgação do Regency para corretores`
- `/empresa avaliar um terreno nos Ingleses para short stay`
- Setor direto: "pede para o financeiro listar o que vence esta semana"

Nada é enviado, publicado ou pago sem o seu "pode". As regras de todos os setores estão no `CLAUDE.md`.

## O que veio do ECC

Fonte: https://github.com/affaan-m/ECC, commit `74ace427be79d3c65126a0ac2c4eb03098d910cf`, licença MIT (`.claude/ECC-LICENSE`), copiado sem alterações:

- Skills: `council`, `market-research`, `marketing-campaign`, `content-engine`, `brand-voice`, `seo`, `short-video-distribution`, `metric-reconciliation`
- Agentes: `typescript-reviewer`, `security-reviewer`

Ficaram de fora os hooks, que rodam comandos automaticamente, e as skills de linguagens e sistemas que a empresa não usa. Algumas skills citam outras que não foram trazidas; os setores ignoram essas referências.

As skills da Ross, Mareto, Dorsal e Regency vêm dos plugins da conta do Alex, não deste repositório. Em outra conta, os setores funcionam sem esse contexto e avisam.
