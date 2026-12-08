<div align="center">

# 🔎 Painel de Compras - SECOM (`v0.1.242`)
### **Portal Unificado Somente Consulta a Dados Públicos • Versão Enxuta para Microsoft 365**
**Idealização, Arquitetura e Desenvolvimento:** Jefferson da Silva Ramos *(Iniciativa Técnica Independente)*

[![Versão v0.1.242](https://img.shields.io/badge/Vers%C3%A3o-v0.1.242_Somente_Consulta-005B36?style=for-the-badge)](#-galeria-interativa-do-sistema-telas-reais-ao-vivo)
[![Microsoft 365](https://img.shields.io/badge/Microsoft_365-SharePoint_%7C_Teams_%7C_Windows_11-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](#-estratégia-em-degraus-por-que-somente-consulta-no-microsoft-365)
[![Dr. Licitino Consultivo](https://img.shields.io/badge/Dr._Licitino-Apoio_Consultivo-0F766E?style=for-the-badge)](#-8-dr-licitino-em-modo-estritamente-consultivo)
[![Cloudflare Workers](https://img.shields.io/badge/Edge_Gateway-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](#-arquitetura-híbrida-de-integração)
[![Lei 14.133/2021](https://img.shields.io/badge/Marco_Legal-Lei_14.133%2F2021_%7C_IN_65%2F2021-005B36?style=for-the-badge)](#-arquitetura-híbrida-de-integração)
[![LGPD](https://img.shields.io/badge/Governan%C3%A7a-Somente_Leitura_%7C_LGPD-1E293B?style=for-the-badge)](#-privacidade-lgpd--conformidade-institucional)

<br/>

> **🌐 [ACESSAR PAINEL AO VIVO NO GITHUB PAGES (MODO SOMENTE CONSULTA)](https://jeffezramos.github.io/painel-secom-showcase/)**

</div>

---

> [!IMPORTANT]
> **Declaração de Autoria e Iniciativa Independente**  
> Este painel é uma **iniciativa pessoal, voluntária e independente de pesquisa e prototipação técnica de Jefferson da Silva Ramos**, motivada pela busca prática por mais clareza, agilidade e segurança jurídica nas rotinas de compras públicas.  
> **O Instituto Nacional de Infectologia Evandro Chagas (INI/Fiocruz) não solicitou, contratou nem homologou este sistema.** Inspirado na trajetória de servidores que em momentos anteriores construíram ferramentas hoje essenciais (como o SGINI), este projeto propõe começar **degrau por degrau**, entregando primeiro uma camada enxuta e funcional de **consulta pública unificada** compatível com as políticas de TI, Segurança da Informação e LGPD.

---

## 🎯 Ecossistema em 4 Repositórios: Sistema Completo vs. Painel Somente Consulta

Para respeitar o amadurecimento institucional, a governança de dados e a separação entre prototipação e ambiente oficial, o trabalho foi estruturado em **2 soluções** distribuídas em **4 repositórios**:

| Produto | Repositório Privado *(Código-Fonte)* | Repositório Público *(Vitrine)* | Escopo e Função |
| :--- | :--- | :--- | :--- |
| **SisComINI** *(Sistema Completo — Futuro)* | [`jeffezramos/SisComINI`](https://github.com/jeffezramos/SisComINI) *(Privado)* | [`jeffezramos/SisComINI-Showcase`](https://github.com/jeffezramos/SisComINI-Showcase) • [Abrir Site Showcase](https://jeffezramos.github.io/SisComINI-Showcase/) | Plataforma completa em constante desenvolvimento: Studio de Preços, Notas Técnicas SEI em 2 quadrantes, auditoria de ETP (Art. 18), dossiês SICAF/PDF e fluxos avançados de instrução. |
| **Painel de Compras - SECOM** *("Filho Pequeno" — Este Showcase)* | [`jeffezramos/painel-de-compras-secom`](https://github.com/jeffezramos/painel-de-compras-secom) *(Privado)* | [`jeffezramos/painel-secom-showcase`](https://github.com/jeffezramos/painel-secom-showcase) • [Abrir Painel Ao Vivo](https://jeffezramos.github.io/painel-secom-showcase/) | **Versão reduzida exclusiva para consulta unificada a dados públicos dentro do Microsoft 365** (`SharePoint Online / Teams / Windows 11`), sem emissão de relatórios não oficiais ou ações decisórias. |

---

## 🪜 Estratégia em Degraus: Por que "Somente Consulta" no Microsoft 365?

Em vez de aguardar longos ciclos de validação para um sistema completo com geração documental e controle decisório, o **Painel de Compras - SECOM** viabiliza o **primeiro degrau prático e seguro**:

1. **Zero Poder Decisório & Zero Documentos Não Oficiais (`isConsultationOnly = true`):**
   - Foram removidos integralmente fluxos de `Relatórios SEI`, `Pesquisas em Elaboração`, `Dossiês PDF`, `Modelo INI`, `Certidões PDF`, `Homologar Item`, `Alterar Situação`, `Editar Justificativa`, `Importar PDF PGC`, `Notas do SECOM` e `Inserir na Justificativa`.
   - Toda decisão administrativa, habilitação formal e juntada documental permanece **100% nos sistemas oficiais do Governo Federal** (Compras.gov.br, PNCP e SEI).
2. **Consultas Públicas Unificadas Funcionando 100% Ao Vivo ("Cantando"):**
   - Embora reduzido em poder decisório, o painel preserva **100% da inteligência de busca e cruzamento público**: Peneira **IN SEGES/ME nº 65/2021**, catálogo **CNBS / CATMAT**, gráficos históricos de **5 anos**, ranking de contratações da **UASG 254492**, **Pregões**, **Atas (SRP)**, **DFDs / PCA**, **Raio-X RFB/SICAF/CGU**, **Notas Fiscais Eletrônicas (NF-e)** com percentual de proximidade CATMAT e transparência ao vivo do status de rede do **SGINI BI**.
3. **Assertividade e Aderência ao Ecossistema Microsoft 365:**
   - O showcase simula com fidelidade a estação corporativa **Windows 11 + Edge + SharePoint Online + Microsoft Teams**, demonstrando *no melhor dos casos* como o painel opera nativamente dentro das ferramentas já licenciadas pela Administração Pública, sujeito à prévia autorização técnica da Cogetic/TI e do Encarregado de Dados.

---

## 🎬 Demonstração Animada em Tempo Real (`v0.1.242`)

<div align="center">
  <img src="./docs/screenshots/painel_secom_showcase_demo.gif" alt="Demonstração animada do Painel de Compras - SECOM v0.1.242 em modo Somente Consulta no Microsoft 365" width="960" />
  <br/>
  <sub><i>Captura contínua em v0.1.242: Início SharePoint + Windows 11 → Modo Teams & Ranking Real UASG 254492 → Pesquisa de Preços CATMAT 269941 (Somente Consulta) → Histórico de 5 Anos & CV% → Fornecedores RFB/SICAF (CREMER) → Pregões UASG 254492 (223 registros) → Notas Fiscais CGU → Espelho NF-e com Proximidade % CATMAT → Listas e Documentos M365 → Apoio Consultivo Dr. Licitino.</i></sub>
</div>

---

## 🖼️ Galeria Interativa do Sistema (Telas Reais ao Vivo)

> *Nota de Privacidade (LGPD — Lei nº 13.709/2018): esta vitrine exibe perfil genérico de leitura (`Modo Leitura M365` / `Institucional M365`), sem exposição de CPFs, senhas, dados pessoais ou e-mails privados de operadores.*

### 1. Início — SharePoint Online & Windows 11 (`Somente Consulta`)
Abertura limpa destacando explicitamente a natureza de ferramenta auxiliar somente consulta idealizada por **Jefferson da Silva Ramos**, com leituras ao vivo das fontes abertas (**`223 Pregões • 1.024 Atas SRP • 231 DFDs`**) e status real da conectividade externa do **SGINI BI** (`Aguardando rede/certificado TI FIOCRUZ`), sem jamais inventar ou simular números indisponíveis.

<div align="center">
  <img src="./docs/screenshots/01_inicio_sharepoint_windows11.png" alt="Início do Painel de Compras - SECOM em Windows 11 e SharePoint Online" width="920" />
</div>

---

### 2. Modo Microsoft Teams & Ranking Ao Vivo da UASG 254492
Alternância instantânea para o layout em guia do **Microsoft Teams**, exibindo o gráfico interativo **`Itens mais contratados pelo INI / Fiocruz`** alimentado diretamente pelas compras homologadas reais da UASG `254492` (`Enoxaparina CATMAT 448982`, `Propofol 305935`, `Meio de Cultura 354345`, `Escetamina 602763`, `Paracetamol 267778`), com filtro por **Todos / Materiais / Serviços** e pesquisa rápida.

<div align="center">
  <img src="./docs/screenshots/02_inicio_teams_ranking.png" alt="Modo Microsoft Teams e Ranking real de CATMATs da UASG 254492" width="920" />
</div>

---

### 3. Pesquisa de Preços & Banco de Referências (`Apenas Consulta`)
Busca unificada no catálogo **Compras.gov.br / CNBS / PNCP** com filtros laterais de classe/PDM/unidade e exibição de **`CATMAT 269941 — ÁLCOOL ETÍLICO 70%`** (`Mediana R$ 6,80` em `104 compras`). Note a remoção total de abas de elaboração (`Pesquisas em Elaboração`, `Relatórios SEI`) e botões de lançamento (`Cotar`), mantendo exclusivamente a consulta e o botão **`Detalhar`**.

<div align="center">
  <img src="./docs/screenshots/03_pesquisa_precos_peneira.png" alt="Pesquisa de Preços em modo Apenas Consulta para CATMAT 269941" width="920" />
</div>

---

### 3b. Detalhamento CATMAT & Série Histórica de 5 Anos (`2022–2026`)
Ao clicar em **`Detalhar`**, o painel exibe a especificação técnica SIASG completa, o embasamento com fórmula interativa (`?`) para **Menor Preço (`R$ 1,1300`)**, **Mediana IN 65/2021 (`R$ 6,6600`)**, **Média (`R$ 8,4077` em `295` amostras)** e **Coeficiente de Variação (`154,25% — Exige saneamento`)**, além do gráfico histórico de **5 anos** destacando aquisições da UASG `254492` — apenas com ações de leitura (`Fechar` e `Consultar Dr. Licitino`).

<div align="center">
  <img src="./docs/screenshots/03b_catmat_detalhe_5_anos.png" alt="Detalhamento CATMAT 269941 com histórico de 5 anos e indicadores IN 65/2021" width="920" />
</div>

---

### 4. Fornecedores & Habilitação (`Raio-X Somente Leitura`)
Consulta ao vivo na **Receita Federal, QSA, SICAF e CGU (CEIS/CNEP/CEPIM)** por CNPJ, razão social ou lista de CNPJs (ex.: **`CREMER S.A.` · `CNPJ 82.641.325/0001-18`**), exibindo filtros por status/UF/porte, cópia rápida de e-mails públicos comerciais e abertura do **Raio-X cadastral** — sem emissão de PDFs ou certidões não oficiais.

<div align="center">
  <img src="./docs/screenshots/04_fornecedores_sicaf_raiox.png" alt="Fornecedores e Habilitação em modo apenas consulta para CREMER S.A." width="920" />
</div>

---

### 5. Pregões Monitorados (`UASG 254492`)
Painel operacional consolidado com os **`223 pregões cadastrados`** da unidade gestora (`R$ 223.402.932,27 homologados`, `25` ativos e `194` homologados/concluídos), filtros por ano, modalidade, fase e NUP SEI, e acesso direto à sessão pública no Compras.gov.br — sem botões de alteração de status ou homologação interna.

<div align="center">
  <img src="./docs/screenshots/05_pregoes_uasg254492.png" alt="Monitoramento em tempo real dos 223 pregões da UASG 254492" width="920" />
</div>

---

### 6. Notas Fiscais Eletrônicas (`Portal da Transparência CGU`)
Consulta ao acervo nacional da **CGU** com pré-filtros rápidos (`FIOCRUZ SIAFI 36201`, `Min. Saúde 36000`, fornecedores e CATMATs), tabela ordenável e exportação de consulta tabular.

<div align="center">
  <img src="./docs/screenshots/06_notas_fiscais_cgu.png" alt="Consulta de Notas Fiscais Eletrônicas da FIOCRUZ na CGU" width="920" />
</div>

---

### 6b. Espelho Oficial da NF-e & Proximidade `% CATMAT` (`CNBS`)
Ao abrir qualquer nota fiscal (ex.: **`NF-e nº 30472` — `LEICA DO BRASIL IMPORTACAO E COMERCIO LTDA`**), o modal apresenta a chave de acesso SEFAZ de 44 dígitos, dados oficiais do emitente e destinatário, e, na seção de itens faturados abaixo, compara automaticamente cada descrição contra o catálogo oficial **CNBS / Compras.gov.br** para sugerir o CATMAT aproximado (`?`) — mantendo exclusivamente redirecionamento oficial (`Ir ao Portal da NF-e`), sem geração de PDFs não oficiais pelo painel.

<div align="center">
  <img src="./docs/screenshots/06b_nfe_detalhe_proximidade_catmat.png" alt="Espelho da NF-e com cruzamento ao vivo CNBS e percentual de proximidade CATMAT" width="920" />
</div>

---

### 7. Listas e Documentos (`Referências M365 & Governança`)
Mapa de atalhos conceituais para integração em **SharePoint Online**, **Microsoft Teams** e referências normativas externas (**IN SEGES/ME nº 65/2021**), reforçando que qualquer implantação corporativa depende de análise e aprovação prévia de TI / Cogetic / Segurança da Informação.

<div align="center">
  <img src="./docs/screenshots/07_listas_documentos_m365.png" alt="Referências M365 e nota de governança independente" width="920" />
</div>

---

### 8. Dr. Licitino em Modo Estritamente Consultivo
Copiloto contextual focado exclusivamente em orientação sobre **Administração Pública, Lei nº 14.133/2021, IN 65/2021, jurisprudência do TCU e história do INI/Fiocruz**, exibindo links oficiais de consulta e botão apenas de cópia da resposta para estudo (`Apoio consultivo • Sem emissão de atos oficiais`).

<div align="center">
  <img src="./docs/screenshots/08_dr_licitino_copilot.png" alt="Assistente Dr. Licitino em modo consultivo sobre o Art. 23 da Lei 14.133/2021" width="920" />
</div>

---

## 🏗️ Arquitetura Híbrida de Integração

```mermaid
flowchart TD
    M365["Ambiente Microsoft 365 (SharePoint Online / Microsoft Teams / Windows 11)"] --> SPA["Painel de Compras - SECOM v0.1.242 (Somente Consulta)"]
    SPA -->|"Ponte HTTPS Read-Only (/api/*)"| GW["Gateway Edge Stateless (Cloudflare Workers)"]
    GW -->|"Catálogo & Proximidade %"| CNBS["CNBS / SERPRO Oficial"]
    GW -->|"Preços 5 Anos & SICAF"| COMP["Compras.gov.br Dados Abertos"]
    GW -->|"Pregões, Atas SRP & DFDs"| PNCP["Portal Nacional de Contratações Públicas (PNCP)"]
    GW -->|"NF-e & Sanções CEIS/CNEP/CEPIM"| CGU["Portal da Transparência (CGU)"]
    GW -.->|"Status Transparente (Rede Interna / TLS)"| SGINI["SGINI BI (Leitura condicionada à rede institucional)"]
```

---

## 🔒 Privacidade, LGPD & Conformidade Institucional

- **Escopo Reduzido por Design:** O repositório público armazena exclusivamente a vitrine compilada (`docs/`) sem código-fonte de backend ou segredos de API; o painel não substitui sistemas estruturantes e não armazena base pessoal de cidadãos ou agentes públicos.
- **Zero Dados Inventados:** Falhas de rede ou restrições de certificado externo (como no endpoint externo do SGINI BI fora da rede interna) são reportadas explicitamente ao operador, sem simulação ou preenchimento fictício.
- **Alinhamento Normativo:** Conduzido em conformidade conceitual com a **Lei nº 14.133/2021**, **IN SEGES/ME nº 65/2021**, **LGPD (Lei nº 13.709/2018)** e **IN GSI/PR nº 5/2021**.

---

## 👨‍💻 Autoria & Propriedade Intelectual

Idealizado, projetado e desenvolvido por **Jefferson da Silva Ramos** *(iniciativa pessoal independente voltada à melhoria contínua de rotinas administrativas em compras públicas)*.

*Copyright © 2026 Jefferson da Silva Ramos. Todos os direitos reservados. Propriedade intelectual protegida nos termos da Lei nº 9.609/1998 e Lei nº 9.610/1998.*
