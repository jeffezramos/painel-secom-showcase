<div align="center">

# 🏛️ Painel de Compras - SECOM (INI / Fiocruz)
### **Showcase Oficial de Evolução & Integração ao Ecossistema Microsoft 365**
#### **Unidade Gestora: UASG 254492 — Instituto Nacional de Infectologia Evandro Chagas (SECOM / INI / Fiocruz)**

[![Microsoft 365 Ready](https://img.shields.io/badge/Microsoft_365-Teams_%26_SharePoint-6264A7?style=for-the-badge&logo=microsoft&logoColor=white)](#-por-que-integrar-ao-ecossistema-microsoft-365)
[![Copilot AI](https://img.shields.io/badge/Assistente_Dr._Licitino-Base_Copilot-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](#-8-assistente-normativo-dr-licitino)
[![Cloudflare Workers](https://img.shields.io/badge/Gateway_Edge-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](#-arquitetura-híbrida-de-integração)
[![React 19](https://img.shields.io/badge/React_19-TypeScript_Strict-3178C6?style=for-the-badge&logo=react&logoColor=white)](#-galeria-interativa-do-sistema)
[![Lei 14.133/2021](https://img.shields.io/badge/Marco_Legal-Lei_14.133%2F2021_%7C_IN_65%2F2021-005B36?style=for-the-badge)](#-arquitetura-híbrida-de-integração)
[![LGPD & ISO 27001](https://img.shields.io/badge/Governan%C3%A7a-LGPD_%7C_ISO_27001%2F27002-1E293B?style=for-the-badge)](#-privacidade-lgpd--proteção-de-dados)

<br/>

> **🌐 [ACESSAR SHOWCASE AO VIVO (GitHub Pages)](https://jeffezramos.github.io/painel-secom-showcase/)** &nbsp;|&nbsp; **🧭 [Coordenadas Técnicas de API (`COORDENADAS_MANUS.md`)](./COORDENADAS_MANUS.md)**

</div>

---

## 🎯 Contextualização: Do Portal Web Standalone (`SisComINI`) à Integração Microsoft (`Painel de Compras - SECOM`)

Este ecossistema apresenta a evolução arquitetural completa das ferramentas de inteligência em compras públicas da **Seção de Compras (SECOM — UASG 254492)** em duas entregas complementares de showcase:

| Vitrine | Escopo e Proposta | Modelo de Operação |
| :--- | :--- | :--- |
| **1. SisComINI (Web Standalone)** | Portal web independente construído do zero para pesquisa de preços, saneamento estatístico, habilitação e acompanhamento da UASG `254492`. | Aplicação web autônoma de borda com autenticação própria, banco relacional D1 e acesso direto às APIs públicas. |
| **2. Painel de Compras - SECOM (Este Showcase)** | **Evolução desenhada para operar embarcada no ambiente Microsoft 365 institucional** da Fiocruz/INI (**Teams**, **SharePoint Online**, **Entra ID** e **Copilot**). | **Preview interativo ao vivo**: combina a simulação fiel da hospedagem Microsoft 365 no topo (*Teams / SharePoint*) com consultas **100% reais e em tempo real** às bases governamentais oficiais. |

---

## 🚀 Por que integrar ao Ecossistema Microsoft 365? (Inovação & Assertividade)

Adotar as ferramentas **Microsoft** já licenciadas e homologadas no setor público transforma um sistema isolado em uma **plataforma corporativa sustentável, auditável e aderente à governança de TI**:

1. **Identidade Única & Segurança Zero-Trust (Microsoft Entra ID / MFA):** No cenário ideal de implantação institucional, o servidor acessa o painel com sua credencial corporativa `@ini.fiocruz.br` / `@fiocruz.br`, eliminando cadastros paralelos e herdando políticas oficiais de MFA, log de auditoria e privilégio mínimo.
2. **Adoção Natural no Fluxo de Trabalho (Microsoft Teams & SharePoint Online):** Em vez de obrigar o pregoeiro e a equipe de planejamento a alternarem dezenas de abas dispersas, o Painel passa a viver como **aba nativa dentro do canal da SECOM no Teams** e como **página corporativa no SharePoint**, próximo às atas, pareceres, planilhas e trâmites de processo.
3. **Inteligência Contextual Segura (Base Copilot):** O assistente **Dr. Licitino** foi desenhado com foco estrito em **Administração Pública, Lei nº 14.133/2021, IN SEGES/ME nº 65/2021 e História do INI/Fiocruz** — evitando dispersão de escopo e preparando a camada conversacional para operar sob a governança de dados do tenant Microsoft da instituição.
4. **Caminho Progressivo de Maturidade ("No Melhor dos Casos"):** Este Showcase demonstra exatamente como a plataforma opera **em capacidade plena**: interface responsiva adaptada ao Teams/SharePoint alimentada em tempo real pelos dados abertos oficiais (**CNBS, Compras.gov.br, PNCP, SICAF, Receita Federal e CGU**), sem necessidade de redigitação manual e com **zero dados fictícios**.

---

## 🎬 Fluxo Completo em Operação (Demonstração Animada)

<div align="center">
  <img src="./docs/screenshots/painel_secom_showcase_demo.gif" alt="Demonstração animada do Painel de Compras - SECOM integrado ao ambiente Microsoft 365" width="960" />
  <br/>
  <sub><i>Navegação real capturada em v0.1.240: Estação Windows 11: Login Seguro → Microsoft Teams → SharePoint Online Login Seguro → Dashboard Teams Sidebar Clean → SharePoint & Demandas SECOM → Pesquisa de Preços / Peneira IN 65/2021 → SICAF & Sanções → Pregões UASG 254492 → Notas Fiscais CGU + % Proximidade CATMAT → Dr. Licitino.</i></sub>
</div>

---

## 🖼️ Galeria Interativa do Sistema (Telas Reais com Dados Oficiais)

> *Nota de Privacidade: em conformidade com a LGPD (Lei nº 13.709/2018), quaisquer identificadores de sessão/usuário não públicos presentes nas capturas foram devidamente ofuscados. Todos os dados licitatórios exibidos (UASG `254492`, CATMATs, empresas públicas fornecedoras, pregões PNCP e NF-es da CGU) provêm de fontes abertas oficiais.*

### 1. Portal de Acesso Seguro & Conformidade Institucional
Gate de entrada protegido por autenticação, suporte a verificação em duas etapas (**2FA TOTP**), recuperação segura e integração visual com o assistente normativo **Dr. Licitino**.

<div align="center">
  <img src="./docs/screenshots/01_login_acesso_seguro.png" alt="Tela de Login e Acesso Seguro do Painel de Compras - SECOM" width="920" />
</div>

---

### 2. Dashboard Executivo Dinâmico — Modo Microsoft Teams
Visão consolidada da **UASG 254492 (INI / Fiocruz)** embarcada na barra superior do **Microsoft Teams**, exibindo indicadores em tempo real (`223` pregões, `1.024` atas SRP, `231/231` DFDs no PCA), latência de conectividade das fontes públicas e botão **Editar Painel / Personalizar** para organização modular pelo servidor.

<div align="center">
  <img src="./docs/screenshots/02_dashboard_m365_teams.png" alt="Dashboard Dinâmica em modo Microsoft Teams" width="920" />
</div>

---

### 3. Alternância SharePoint Online & Demandas em Trâmite (SECOM)
Com um clique na barra superior, a mesma aplicação alterna para a visualização **SharePoint Online**, expondo o resumo operacional da UASG (`SIASG 36201 · CNPJ 33.781.055/0010-26`) e a fila real de **231 demandas (DFDs)** vinculadas aos códigos CATMAT e setores demandantes do INI.

<div align="center">
  <img src="./docs/screenshots/03_dashboard_dinamico_sharepoint.png" alt="Visão SharePoint Online com Demandas em Trâmite SECOM" width="920" />
</div>

---

### 4. Pesquisa de Preços Unificada, Saneamento IN 65/2021 & Histórico de 5 Anos
Pesquisa facilitada por palavra-chave ou código **CATMAT/CATSER** unificando **CNBS + Compras.gov.br + PNCP**. O detalhamento calcula instantaneamente **Menor Preço, Mediana (IN 65/2021), Média e Coeficiente de Variação (`CV%`)** com alerta automático de saneamento e gráfico interativo de **preços homologados dos últimos 5 anos** (incluindo destaque para contratações da própria UASG `254492`).

<div align="center">
  <img src="./docs/screenshots/04_pesquisa_precos_peneira.png" alt="Detalhamento CATMAT 269941 com Saneamento IN 65/2021 e Histórico de 5 Anos" width="920" />
</div>

---

### 5. Fornecedores & Habilitação (SICAF + RFB + QSA + Sanções CGU)
Pesquisa por razão social, CNPJ ou CATMAT já adjudicado, cruzando ao vivo **Receita Federal**, status no **SICAF (`Apto`)**, **Quadro Societário e de Administradores (QSA)** e checagem automática de idoneidade em **CEIS, CNEP, CEPIM e Acordos de Leniência (CGU)**.

<div align="center">
  <img src="./docs/screenshots/05_fornecedores_sicaf_raiox.png" alt="Busca e Habilitação de Fornecedores no SICAF" width="920" />
</div>

<div align="center">
  <img src="./docs/screenshots/05b_raiox_fornecedor_sancoes.png" alt="Raio-X do Fornecedor com QSA e Consulta de Sanções CGU" width="920" />
</div>

---

### 6. Controle & Acompanhamento de Pregões da UASG 254492
Monitoramento centralizado das **223 licitações** da UASG (`R$ 223.402.932,27` homologados, processos em andamento e encerrados), com busca por número do pregão, **processo SEI (`25029.XXXXXX/202X-XX`)**, objeto, ano, modalidade, fase operacional e abertura dos itens/vencedores.

<div align="center">
  <img src="./docs/screenshots/06_pregoes_uasg254492.png" alt="Controle e Acompanhamento de Pregões da UASG 254492" width="920" />
</div>

---

### 7. Notas Fiscais Eletrônicas (CGU) & Cruzamento Automático `%` CATMAT (CNBS)
Consulta direta ao acervo oficial de **Notas Fiscais Eletrônicas do Portal da Transparência (CGU)** por órgão (`FIOCRUZ 36201`, `Min. Saúde 36000` ou busca nacional), CNPJ emitente ou produto. Ao abrir o espelho da NF-e, cada item faturado é cruzado ao vivo com o catálogo oficial **CNBS**, exibindo o **CATMAT aproximado, o percentual exato de proximidade (`%`), o critério calculado (termos + PDM + NCM)** e atalho em 1 clique para o Banco de Preços e Pregões do item.

<div align="center">
  <img src="./docs/screenshots/07_notas_fiscais_cgu_catmat.png" alt="Consulta de Notas Fiscais Eletrônicas da FIOCRUZ na CGU" width="920" />
</div>

<div align="center">
  <img src="./docs/screenshots/07b_nfe_detalhe_proximidade_catmat.png" alt="Espelho da NF-e com Cruzamento e % de Proximidade CATMAT no CNBS" width="920" />
</div>

---

### 8. Assistente Normativo **Dr. Licitino**
Copiloto especializado que acompanha o contexto da tela ativa (ex.: `CATMAT 269941`), fundamentando análises no **Art. 23 e Art. 59 da Lei nº 14.133/2021** e na **IN SEGES/ME nº 65/2021**, oferecendo inserção direta na justificativa e mantendo resposta estritamente delimitada à **Administração Pública e à história do INI/Fiocruz**.

<div align="center">
  <img src="./docs/screenshots/08_dr_licitino_copilot.png" alt="Consultor Dr. Licitino aberto respondendo com base na Lei 14.133/2021" width="920" />
</div>

---

## 🏗️ Arquitetura Híbrida de Integração

```mermaid
flowchart TD
    M365["Ambiente Microsoft 365 (Teams / SharePoint Showcase)"] --> SPA["Painel de Compras - SECOM (Frontend React / Vite)"]
    SPA -->|"Ponte HTTPS Segura"| GW["Gateway Serverless de Borda (Cloudflare Worker)"]
    GW -->|"Catálogo & PDMs"| CNBS["CNBS / SERPRO Oficial"]
    GW -->|"Preços, Homologados & SICAF"| COMP["Dados Abertos Compras.gov.br"]
    GW -->|"Pregões, Atas, DFDs & Itens"| PNCP["Portal Nacional de Contratações Públicas (PNCP)"]
    GW -->|"NF-e + Sanções CEIS/CNEP/CEPIM"| CGU["Portal da Transparência (CGU)"]
    GW -->|"Autenticação 2FA & Preferências"| D1["Banco Relacional D1 + Criptografia AES-GCM"]
```

---

## 🔒 Privacidade, LGPD & Proteção de Dados

- **Separação de Repositórios:** Este repositório público hospeda exclusivamente a **vitrine estática compilada (`docs/`)**, as capturas sanitizadas e as coordenadas públicas de demonstração (`COORDENADAS_MANUS.md`). O código-fonte completo da aplicação, regras de servidor (`worker.ts`, `server.ts`), variáveis de ambiente e segredos de API permanecem isolados em repositório privado.
- **Zero Dados Inventados:** Em estrita observância aos princípios da Administração Pública e à Lei nº 14.133/2021, nenhuma tela exibe métricas, CNPJs, preços ou notas fiscais simuladas.
- **Conformidade & Segurança:** Controle de acesso autenticado com suporte a **2FA TOTP (RFC 6238)**, bloqueio preventivo contra força bruta e alinhamento estrutural à **LGPD (Lei nº 13.709/2018)** e normas **ISO/IEC 27001 / 27002**.

---

## 👨‍💻 Autoria & Propriedade Intelectual

Idealizado, projetado e desenvolvido originalmente por **Jefferson da Silva Ramos** *(Assistente de Gestão IV – SECOM / INI / Fiocruz · Graduando em Análise e Desenvolvimento de Sistemas)*.

*Copyright © 2026 Jefferson da Silva Ramos. Todos os direitos reservados. Propriedade intelectual protegida nos termos da Lei nº 9.609/1998 e da Lei nº 9.610/1998.*
