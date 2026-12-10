<div align="center">

# 🔎 Painel de Compras - SECOM (`v0.1.248`)
### **Portal Unificado Somente Consulta a Dados Públicos • Versão Enxuta para Microsoft 365**
**Idealização, Arquitetura e Desenvolvimento:** Jefferson da Silva Ramos *(Iniciativa Técnica Independente — Sem Vínculo Oficial com o INI/Fiocruz)*

[![Versão v0.1.248](https://img.shields.io/badge/Vers%C3%A3o-v0.1.248_Somente_Consulta-005B36?style=for-the-badge)](#-galeria-interativa-do-sistema-telas-reais-ao-vivo)
[![Showcase Aberto Sem Login](https://img.shields.io/badge/GitHub_Pages-Acesso_P%C3%BAblico_Sem_Login-0F766E?style=for-the-badge)](https://jeffezramos.github.io/painel-secom-showcase/)
[![Projeto Anterior Completo](https://img.shields.io/badge/Projeto_Integrado-Ver_Projeto_Anterior_Completo-065F46?style=for-the-badge)](https://github.com/jeffezramos/SisComINI-Showcase)
[![Microsoft 365](https://img.shields.io/badge/Microsoft_365-SharePoint_%7C_Teams_%7C_Windows_11-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](#-estratégia-em-degraus-por-que-somente-consulta-no-microsoft-365)
[![Zero SGINI Zero PII](https://img.shields.io/badge/Dados_P%C3%BAblicos-Zero_SGINI_%7C_Zero_PII-1E293B?style=for-the-badge)](#-seguran%C3%A7a-transpar%C3%AAncia-p%C3%BAblica-e-conformidade-lgpd)

<br/>

> **🌐 [ACESSAR PAINEL AO VIVO (SEM LOGIN • SOMENTE DADOS PÚBLICOS)](https://jeffezramos.github.io/painel-secom-showcase/)**  
> **🏛️ [VISITAR A VITRINE DO PROJETO-MÃE COMPLETO (`SisComINI`)](https://jeffezramos.github.io/SisComINI-Showcase/)** • **👤 [VOLTAR AO PORTFÓLIO @JEFFEZRAMOS](https://github.com/jeffezramos/jeffezramos)**

</div>

---

> [!IMPORTANT]
> **Vitrine Pública Interativa Sem Login — 100% Dados Abertos Governamentais (Zero SGINI / Zero Dados Sensíveis)**  
> Esta página GitHub Pages foi publicada especificamente para permitir que **qualquer avaliador, gestor, pregoeiro ou equipe de TI visualize e teste o sistema ao vivo sem necessidade de login ou credencial prévia**, precisamente porque **expõe exclusivamente dados públicos governamentais já abertos por lei** (`Compras.gov.br`, `PNCP`, `CNBS`, `Receita Federal/BrasilAPI` e `Portal da Transparência CGU`).  
> Por decisão rigorosa de segurança (`publicShowcaseGuard`), este showcase opera **sem qualquer acesso a bases internas do SGINI**, **sem relatórios SEI/D1 privados** e **sem qualquer dado pessoal sensível (PII)**.

> [!NOTE]
> **Declaração de Autoria e Iniciativa Pessoal Independente**  
> Este projeto é uma **iniciativa técnica pessoal, voluntária e independente idealizada e desenvolvida por Jefferson da Silva Ramos**, nascida da experiência prática cotidiana em compras públicas sob a Lei nº 14.133/2021.  
> **O INI/Fiocruz não solicitou, contratou nem homologou este sistema.** Inspirado em histórias anteriores de servidores que construíram soluções internas hoje indispensáveis (como o SGINI), este trabalho adota uma estratégia responsável em degraus: começar por uma ferramenta **estritamente somente consulta** no Microsoft 365 antes de pleitear evoluções institucionais maiores.

---

## 🔗 Ecossistema Integrado em 4 Repositórios (Dois Projetos que se Conversam)

O **Painel de Compras - SECOM** é o *"filho pequeno"* enxuto e somente-leitura derivado do [**SisComINI**](https://github.com/jeffezramos/SisComINI-Showcase). Ambos os sistemas mantêm separação rigorosa entre código-fonte privado (backend/regras internas/2FA) e vitrine pública compilada no GitHub Pages:

| Solução | Repositório Privado *(Código-Fonte)* | Vitrine Pública *(GitHub Pages Sem Login)* | Escopo e Função Complementar |
| :--- | :--- | :--- | :--- |
| **Painel de Compras - SECOM** *(Este Repositório)* | [`jeffezramos/painel-de-compras-secom`](https://github.com/jeffezramos/painel-de-compras-secom) *(Privado)* | [`jeffezramos/painel-secom-showcase`](https://github.com/jeffezramos/painel-secom-showcase) • **[Abrir Painel Ao Vivo ↗](https://jeffezramos.github.io/painel-secom-showcase/)** | **Primeiro degrau prático no Microsoft 365** (`SharePoint Online / Teams / Windows 11`): versão enxuta em **modo estritamente Somente Consulta** sobre APIs públicas abertas, sem minutas SEI, sem decisões e sem documentos não oficiais. |
| **SisComINI** *(Sistema Completo — Visão Futura)* | [`jeffezramos/SisComINI`](https://github.com/jeffezramos/SisComINI) *(Privado)* | [`jeffezramos/SisComINI-Showcase`](https://github.com/jeffezramos/SisComINI-Showcase) • **[Abrir SisComINI Ao Vivo ↗](https://jeffezramos.github.io/SisComINI-Showcase/)** | **Plataforma completa em desenvolvimento contínuo**: Studio de Preços IN 65/2021, saneamento `CV%`, minutas de Nota Técnica SEI em 2 quadrantes, auditoria de ETP (Art. 18), Raio-X cadastral e Copiloto Dr. Licitino. |

---

## 🪜 Estratégia em Degraus: Por que "Somente Consulta" no Microsoft 365?

1. **Zero Poder Decisório & Zero Documentos Não Oficiais (`isConsultationOnly = true`):**
   - Suprimidos integralmente `Relatórios SEI`, `Pesquisas em Elaboração`, `Lixeira`, `Dossiês & SICAF PDF`, `Modelo INI`, `Certidões PDF`, `Homologar Item`, `Alterar Situação`, `Editar Justificativa`, `Importar PDF PGC`, `Notas do SECOM` e `Inserir na Justificativa`.
   - Toda formalização administrativa e ato oficial permanecem **100% nos sistemas governamentais oficiais** (`Compras.gov.br`, `PNCP` e `SEI`).
2. **Inteligência de Consulta Unificada 100% Funcional Ao Vivo ("Cantando"):**
   - Pesquisa unificada **IN SEGES/ME nº 65/2021**, catálogo **CNBS / CATMAT**, gráficos históricos de **5 anos**, ranking em tempo real da **UASG 254492**, **Pregões (`223`)**, **Atas SRP (`1.024`)**, **DFDs & PCA (`231`)**, **Raio-X RFB/QSA/SICAF/CGU**, **Notas Fiscais Eletrônicas (NF-e CGU)** com percentual de proximidade CATMAT e **Dr. Licitino** em modo estritamente consultivo.
3. **Assertividade Nativa para o Microsoft 365 Institucional:**
   - Demonstra *no melhor dos casos* como a aplicação opera embarcada em **SharePoint Online**, **Microsoft Teams** e **Windows 11 Edge**, aproveitando ferramentas corporativas já licenciadas pela Administração Pública, sempre condicionada à avaliação e autorização formal da TI / Cogetic e do Encarregado de Dados (DPO).

---

## 🛡️ Segurança, Transparência Pública e Conformidade LGPD

A arquitetura desta vitrine pública foi auditada em código-fonte e no bundle final compilado (`dist/assets/*.js`) e validada por suíte automatizada Playwright:

- **Zero Dados do SGINI & Zero Tokens no Cliente:** URLs internas e tokens SGINI jamais existem no frontend compilado; rotas `/api/sgini/*`, badges `sginiRef`, selos `DEM SGINI` e exportações SGINI CSV são bloqueados automaticamente na vitrine pública (`isPublicShowcaseMode()`).
- **Zero Dados Pessoais Sensíveis (LGPD — Lei nº 13.709/2018):** Nenhum CPF, senha, e-mail privado, sessão `/api/auth/session` ou lista de servidores `/api/auth/users` é trafegado ou exibido nas GitHub Pages — a própria tela visual inicial substitui formulários de CPF/senha por **"Iniciar Painel"**.
- **Isolamento Estrito do Banco Privado (D1):** Chamadas a `/api/pesquisa-preco/reports`, `/api/habilitacao/reports`, `/api/etp/reports` e `/api/auth/audit-logs`, bem como arquivos PDF internos (`pdfs/`), são bloqueados por código no build público.
- **Zero Dados Inventados ("Regra de Ouro"):** Nenhuma tabela, ata, CNPJ ou preço é simulado ou fabricado em código; quando uma API governamental oscila, o sistema exibe honestamente a falha de origem.
- **Transparência Matemática Auditável (`?`):** Toda métrica estatística (Média, Mediana, Menor Preço, CV%, Proximidade `% CATMAT`) acompanha explicação normativa e fórmula exata ao alcance de um clique.

---

## 🎬 Demonstração Contínua em Tempo Real (`v0.1.248`)

<div align="center">
  <img src="./docs/screenshots/painel_secom_showcase_demo.gif" alt="Demonstração animada do Painel de Compras - SECOM v0.1.248 operando com tela inicial pública Iniciar Painel e zero SGINI no Microsoft 365" width="960" />
  <br/>
  <sub><i>Fluxo real verificado em v0.1.248: Tela Inicial Pública ("Iniciar Painel", zero campos de CPF/senha) → Início SharePoint + Windows 11 (Zero SGINI / Comparar com SisComINI) → Modo Teams & Ranking Real UASG 254492 → Pesquisa de Preços CATMAT 269941 (Somente Consulta) → Histórico de 5 Anos & CV% → Fornecedores RFB/SICAF (CREMER) → Pregões UASG 254492 (223 registros) → Notas Fiscais CGU → Espelho NF-e & Proximidade % CATMAT → Listas e Documentos M365 → Apoio Consultivo Dr. Licitino.</i></sub>
</div>

---

## 🖼️ Galeria Interativa do Sistema (`v0.1.248`)

### 0. Tela Inicial da Vitrine Pública — `"Iniciar Painel"` (`Sem Login • Zero SGINI • Zero PII`)
Portal visual de boas-vindas preservando a estética institucional verde-esmeralda, substituindo integralmente os formulários de CPF, senha e cadastro pelo botão **`Iniciar Painel`** e atalho cruzado para o **`Projeto Anterior Completo`**.

<div align="center">
  <img src="./docs/screenshots/00_tela_inicial_vitrine.png" alt="Tela inicial pública da vitrine Painel de Compras - SECOM v0.1.248 com botão Iniciar Painel" width="920" />
</div>

---

### 1. Início — SharePoint Online & Windows 11 (`Somente Dados Públicos • Sem SGINI`)
Tela inicial pós-abertura com aviso explícito de vitrine aberta sem login, **selo `Somente Dados Públicos • Sem SGINI`**, link direto **`Comparar com SisComINI ↗`** e contadores reais ao vivo das bases abertas (**`223 Pregões • 1.024 Atas SRP • 231 DFDs`**).

<div align="center">
  <img src="./docs/screenshots/01_inicio_sharepoint_windows11.png" alt="Início do Painel de Compras - SECOM v0.1.248 no SharePoint Online e Windows 11 sem SGINI" width="920" />
</div>

---

### 2. Modo Microsoft Teams & Ranking Ao Vivo da UASG 254492
Alternância imediata para a experiência em aba do **Microsoft Teams**, exibindo o gráfico interativo **`Itens mais contratados pelo INI / Fiocruz`** obtido diretamente de compras homologadas públicas no PNCP/Compras.gov (`Enoxaparina 448982`, `Cloreto de Sódio 268236`, `Glicose 270092`, `Heparina 272796`, `Propofol 305935`).

<div align="center">
  <img src="./docs/screenshots/02_inicio_teams_ranking.png" alt="Modo Microsoft Teams e ranking real de CATMATs da UASG 254492" width="920" />
</div>

---

### 3. Pesquisa de Preços & Peneira IN 65/2021 (`Apenas Consulta`)
Busca ao vivo para **`CATMAT 269941 — ÁLCOOL ETÍLICO 70%`** sem qualquer botão de elaboração ou edição (`Pesquisas em Elaboração`, `Relatórios SEI` e `Cotar` removidos), mantendo integralmente filtros estatísticos e detalhamento.

<div align="center">
  <img src="./docs/screenshots/03_pesquisa_precos_peneira.png" alt="Pesquisa de Preços em modo Apenas Consulta para CATMAT 269941" width="920" />
</div>

---

### 3b. Série Histórica de 5 Anos (`2022–2026`) & Fórmula Auditável (`?`)
Detalhamento completo da especificação SIASG, **Menor Preço**, **Mediana IN 65/2021**, **Média**, **Coeficiente de Variação (`CV%`)** com tooltip matemático (`?`) e histórico de 5 anos destacando compras da UASG `254492`.

<div align="center">
  <img src="./docs/screenshots/03b_catmat_detalhe_5_anos.png" alt="Detalhamento CATMAT 269941 com gráfico histórico de 5 anos e IN 65/2021" width="920" />
</div>

---

### 4. Fornecedores & Habilitação (`Raio-X Somente Leitura`)
Consulta pública ao vivo na **Receita Federal, QSA, SICAF e CGU (CEIS/CNEP/CEPIM)** (ex.: **`CREMER S.A.` · `CNPJ 82.641.325/0001-18`**), sem emissão de PDFs ou certidões sintéticas.

<div align="center">
  <img src="./docs/screenshots/04_fornecedores_sicaf_raiox.png" alt="Raio-X de fornecedores em modo apenas consulta para CREMER S.A." width="920" />
</div>

---

### 5. Controle Somente Leitura de Pregões (`UASG 254492`)
Painel consolidado com os **`223 pregões`** da UASG no PNCP, fases públicas, filtros e links diretos para o portal oficial — zero botões de alteração ou homologação.

<div align="center">
  <img src="./docs/screenshots/05_pregoes_uasg254492.png" alt="Monitoramento público de Pregões da UASG 254492" width="920" />
</div>

---

### 6. Notas Fiscais Eletrônicas (`Portal da Transparência CGU`) & Proximidade `% CATMAT` (`CNBS`)
Consulta nacional à **CGU** com pré-filtros rápidos (`FIOCRUZ 36201`, `Min. Saúde 36000`) e abertura do **Espelho Oficial da NF-e** com chave SEFAZ de 44 dígitos, cruzamento em tempo real contra o **CNBS/SERPRO** e sugestão de percentual de proximidade CATMAT (`?`) para conferência humana.

<div align="center">
  <img src="./docs/screenshots/06_notas_fiscais_cgu.png" alt="Consulta de Notas Fiscais Eletrônicas na CGU" width="920" />
  <br/><br/>
  <img src="./docs/screenshots/06b_nfe_detalhe_proximidade_catmat.png" alt="Espelho oficial da NF-e com cruzamento ao vivo CNBS" width="920" />
</div>

---

### 7. Listas e Documentos M365 & Copiloto Normativo Dr. Licitino
Referências conceituais para integração em **SharePoint Online** / **Microsoft Teams** e copiloto consultivo estritamente focado em **Lei nº 14.133/2021**, **IN 65/2021** e **Acórdãos do TCU**, respondendo com citação normativa e sem emissão de atos oficiais.

<div align="center">
  <img src="./docs/screenshots/07_listas_documentos_m365.png" alt="Listas e Documentos conceituais no Microsoft 365" width="920" />
  <br/><br/>
  <img src="./docs/screenshots/08_dr_licitino_copilot.png" alt="Dr. Licitino respondendo sobre o Art. 23 da Lei 14.133/2021 em modo consultivo" width="920" />
</div>

---

## 🏗️ Arquitetura Híbrida & Isolamento da Vitrine Pública

```mermaid
flowchart TD
    M365["Microsoft 365 (SharePoint Online / Teams / Windows 11)"] --> SPA["Painel de Compras - SECOM v0.1.248<br/>(isConsultationOnly + isPublicShowcaseMode)"]
    SPA <-->|"Alternar para Sistema Completo"| SIS["Vitrine SisComINI v0.1.261<br/>(github.io/SisComINI-Showcase)"]
    SPA -->|"HTTPS Read-Only (/api/* Públicos)"| GW["Gateway Edge Stateless (Cloudflare Workers)"]
    GW -->|"Catálogo & Proximidade %"| CNBS["CNBS / SERPRO Oficial"]
    GW -->|"Preços 5 Anos & SICAF"| COMP["Compras.gov.br Dados Abertos"]
    GW -->|"Pregões, Atas SRP & DFDs Públicos"| PNCP["PNCP Oficial"]
    GW -->|"NF-e & Sanções CEIS/CNEP/CEPIM"| CGU["Portal da Transparência (CGU)"]
    SPA -.-x|"BLOQUEADO NA VITRINE PÚBLICA"| PRIV["SGINI Interno • Sessões/PII • Relatórios SEI/D1"]
```

---

## 👨‍💻 Autoria & Propriedade Intelectual

Idealizado, projetado e desenvolvido por **Jefferson da Silva Ramos** *(iniciativa pessoal independente voltada à melhoria contínua de rotinas administrativas em compras públicas)*.

*Copyright © 2026 Jefferson da Silva Ramos. Todos os direitos reservados. Propriedade intelectual protegida nos termos da Lei nº 9.609/1998 e Lei nº 9.610/1998.*

<div align="center">
  <sub><b>Painel de Compras - SECOM</b> • Idealizado e desenvolvido por <a href="https://github.com/jeffezramos"><b>Jefferson da Silva Ramos</b></a> • <a href="https://github.com/jeffezramos/jeffezramos">Voltar ao Portfólio</a></sub>
</div>
