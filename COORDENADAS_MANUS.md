# Coordenadas Técnicas de Integração para o Showcase (Painel de Compras - SECOM)

> **Unidade Gestora**: UASG `254492` — Instituto Nacional de Infectologia Evandro Chagas (INI / Fiocruz)  
> **Autoria**: Jefferson da Silva Ramos (SECOM / INI / Fiocruz)  
> **Gateway de APIs em Produção (CORS liberado `Access-Control-Allow-Origin: *`)**: `https://siscomini.jeffezramos.workers.dev`  
> **Showcase Estático em Produção (GitHub Pages)**: `https://jeffezramos.github.io/painel-secom-showcase/`

---

## Como o Manus deve operar este Showcase (2 Modos Possíveis)

### Modo A — Servir o Showcase Oficial Compilado (Mais Rápido e Zero Erro)
A pasta `docs/` deste repositório já contém o frontend completo e testado (`v0.1.239`) compilado com caminhos relativos (`./`) e ponte automática que direciona toda requisição `/api/...` para `https://siscomini.jeffezramos.workers.dev/api/...`:
1. Copie/sirva todo o conteúdo de `docs/` na raiz `/` do preview web do Manus.
2. Garanta fallback de SPA para `index.html`.
3. Todas as telas, gráficos, saneamento estatístico, filtros, módulos de Pregões/Atas/DFDs, SICAF e NF-e com `%` CATMAT passarão a funcionar ao vivo no link do Manus.

### Modo B — Conectar a UI do Manus diretamente às nossas APIs Reais
Se mantiver a interface própria construída no preview do Manus:
- **PROIBIDO** exibir avisos de *"Preview somente leitura"*, *"Consulta não conectada"*, *"Valores monetários não são exibidos"* ou *"Sem confirmação"*.
- **PROIBIDO** fazer `fetch` direto do navegador para `pncp.gov.br` (gera timeout e CORS).
- **PROIBIDO** inventar ou mockar dados (Lei nº 14.133/2021 — usar apenas dados concretos retornados pelo Worker).
- Conecte cada tela exatamente nos endpoints abaixo em `https://siscomini.jeffezramos.workers.dev`:

---

## Mapa Oficial de Endpoints & Contratos JSON Reais

### 0. Saúde do Gateway
- `GET /api/health`
  - Resposta esperada: `{ status: "ok", service: "Painel de Compras - SECOM", uasg: "254492", version: "0.1.237", d1_bound: true }`

### 1. Início / Dashboard Dinâmico da UASG 254492
- `GET /api/banco-precos/uasg-254492/ranking` → `{ totalCatmats, totalCatsers, ranking: [...] }` (ranking real dos itens mais contratados pelo INI/Fiocruz).
- `GET /api/pregoes` → `{ total, pregoes: [...] }`
- `GET /api/atas` → `{ total, atas: [...] }`
- `GET /api/dfds` → `{ total, dfds: [...] }`
- Use esses retornos para montar KPIs numéricos reais e gráficos dinâmicos por ano/modalidade/categoria.

### 2. Pesquisa de Preços (CATMAT/CATSER + Compras.gov.br + PNCP + Saneamento IN 65/2021 + Homologados)
Permita pesquisa aberta por **palavra-chave** (ex.: `dipirona`) ou **código CATMAT/CATSER** (ex.: `269941`), sem exigir código numérico de modalidade:
- **Sugestões / Busca Unificada CNBS**:
  - `GET /api/cnbs/hint?palavra=dipirona` → `{ suggestions: [{ codigo, nome, tipo }] }`
  - `GET /api/cnbs/busca-palavra?palavra=dipirona` → `{ pdms: [...], servicos: [...] }`
  - `GET /api/cnbs/item-por-codigo?codigo=269941` → `{ material: { codigoPdm, codigoItem, nomePdm, ... }, servico }`
  - `GET /api/cnbs/pdm-detalhes?codigo_pdm=2259` → `{ itens: [...], unidadesFornecimento: [...], caracteristicas: [...] }`
- **Catálogo e Pesquisa de Preços Compras.gov.br (valores unitários reais em R$)**:
  - `GET /api/compras/catalogo/materiais?query=dipirona` → `{ totalRegistros, resultado: [...] }`
  - `GET /api/compras/pesquisa-preco/material?codigo=269941` → `{ totalRegistros, resultado: [...] }`
  - `GET /api/compras/pesquisa-preco/servico?codigo=1490` → `{ totalRegistros, resultado: [...] }`
- **Busca PNCP + Fallback Dados Abertos 14.133 / ARP**:
  - `GET /api/banco-precos/pncp-search?q=dipirona` → `{ total, inciso, fundamentacao, itens: [...] }`
- **Peneira / Saneamento Estatístico (IN SEGES/ME nº 65/2021)**:
  - `POST /api/banco-precos/peneira` com JSON `{"query": "269941", "tipo": "material"}` (aceita `query` ou `termo`).
  - Exibir Média, Mediana, Menor Preço, Coeficiente de Variação (CV%), Desvio Padrão, outliers saneados e checkbox/botão para excluir amostras manualmente recalculando na hora, sempre com indicador `?` mostrando a fórmula matemática.
- **Preços Homologados & Similares**:
  - `GET /api/banco-precos/itens/269941/precos-homologados` → `{ precos: [...] }`
  - `GET /api/banco-precos/catmat/269941/similares` → `{ similares: [...] }`

### 3. Fornecedores & Habilitação (SICAF + Receita Federal + Sanções CGU)
- `GET /api/fornecedores/buscar?q=CREMER` (aceita razão social ou CNPJ) → `{ total, fornecedores: [...] }`
- `GET /api/fornecedores/cnpj/82641325000118` (CNPJ 14 dígitos sem pontuação) → `{ razaoSocial, cnpj, sicaf: {...}, receita: {...}, certidoes: {...} }`
- `GET /api/fornecedores/por-catmat?catmat=269941` → `{ fornecedores: [...] }`
- `GET /api/fornecedor/sancoes/82641325000118` *(atenção: `/fornecedor/` no singular!)* → `{ ceis, cnep, ceaf, cepim, leniencia, cadastrosConsultados, sancoes: [...] }`

### 4. DFD & PCA, Pregões e Atas (SRP) — UASG 254492
- **DFDs/PCA**: `GET /api/dfds`
- **Pregões da UASG 254492**:
  - Listagem: `GET /api/pregoes` (cada item tem `id_compra`, ex.: `25449205001142026`, `numero_compra`, `objeto`, `ano`)
  - Detalhamento com itens, CATMATs e vencedores: `GET /api/pregoes/25449205001142026` → `{ success: true, pregao: { ..., itens: [...] } }`
- **Atas de Registro de Preços (UASG 254492)**:
  - Listagem: `GET /api/atas` (cada ata tem `numeroControlePncpAta`, ex.: `33781055000135-1-001214/2025-000047`)
  - Detalhamento com itens, CATMATs, fornecedores e saldos: `GET /api/atas/33781055000135-1-001214_2025-000047` *(trocar `/` por `_`)* → `{ success: true, ata: { ..., itens: [...] } }`
- **ETPs / Contratações PNCP**: `GET /api/pncp/etps?ano=2025&q=hospitalar`

### 5. Notas Fiscais Eletrônicas (Portal da Transparência CGU + % Proximidade CATMAT)
- **Listagem Inicial (padrão FIOCRUZ `36201`, com fallback automático Min. Saúde `36000` / Nacional)**:
  - `GET /api/transparencia/notas-fiscais?codigo_orgao=36201`
  - Filtros opcionais: `&nome_produto=DIPIRONA`, `&cnpj_emitente=61190096000192`, `&codigo_orgao=36000` ou `ALL`
- **Detalhe da NF-e com Matching Automático CNBS (`%` de proximidade)**:
  - `GET /api/transparencia/notas-fiscais/detalhe/:chaveNotaFiscal` (chave de 44 dígitos)
  - Retorna `itens[]`, cada um contendo:
    - `descricaoProdutoServico`, `codigoNcmSh`, `quantidade`, `unidade`, `valorUnitario`, `valor`
    - `catmatAproximado`: `{ codigoItem, nomePdm, descricaoOficial, unidadePadrao, similaridadePercentual, criterio }`
    - `catmatsAlternativos`: até 3 alternativas clicáveis com suas respectivas porcentagens.

### 6. Assistente Dr. Licitino
- `POST /api/licitino/chat` com JSON `{"message": "..."}` → `{ reply: "..." }`
