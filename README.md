# Painel de Compras - SECOM (INI / Fiocruz — UASG 254492) — Showcase Oficial

> **Vitrine Pública Interativa de Demonstração**  
> **Autoria e Idealização**: Jefferson da Silva Ramos (Assistente de Gestão IV – SECOM / INI / Fiocruz)  
> **Versão Sincronizada**: `0.1.239`  
> **Marco Legal**: Lei nº 14.133/2021 · IN SEGES/ME nº 65/2021 · Decreto nº 11.462/2023 (SRP) · LGPD (Lei nº 13.709/2018)

---

## 🌐 Links Principais

- **Showcase Ao Vivo (GitHub Pages):** https://jeffezramos.github.io/painel-secom-showcase/
- **Coordenadas Técnicas de Integração (para Manus / Preview Externo):** [`COORDENADAS_MANUS.md`](./COORDENADAS_MANUS.md)
- **Gateway Público em Produção (Cloudflare Worker):** `https://siscomini.jeffezramos.workers.dev/api/health`

---

## 🧩 O que este Showcase demonstra (Arquitetura & Integração)

Este repositório público hospeda exclusivamente a **camada de apresentação estática (frontend)** em `docs/` e a documentação de integração em [`COORDENADAS_MANUS.md`](./COORDENADAS_MANUS.md), mantendo o código-fonte do motor backend, regras de autenticação D1 e segredos institucionais protegidos em repositório privado.

1. **Simulação Visual do Ambiente Microsoft 365 (Teams / SharePoint)**:
   - A barra superior (`M365 Showcase`) permite alternar entre os modos **Teams** e **SharePoint**, demonstrando visualmente como a aplicação operará embarcada no ecossistema Microsoft 365 da Fiocruz/INI após a migração institucional.
2. **Integração Ao Vivo com Fontes Públicas Oficiais (Zero Dados Fictícios)**:
   - Toda consulta é feita em tempo real via gateway `https://siscomini.jeffezramos.workers.dev` diretamente em:
     - **CNBS & Compras.gov.br** (CATMAT, CATSER, características PDM, Pesquisa de Preços IN 65/2021 e Preços Homologados);
     - **PNCP** (Pregões Eletrônicos, Atas de Registro de Preços, Itens e DFDs/PCA da UASG `254492`);
     - **SICAF / Receita Federal & CGU** (Consulta cadastral de fornecedores, certidões e sanções CEIS/CNEP/CEPIM);
     - **Portal da Transparência — NF-e (CGU)** com cálculo automático de **proximidade semântica (`%`) entre item faturado e CATMAT oficial do CNBS**.

---

*Copyright © 2026 Jefferson da Silva Ramos. Todos os direitos reservados (Lei nº 9.609/1998 e Lei nº 9.610/1998).*
