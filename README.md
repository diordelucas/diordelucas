<!-- BANNER -->
<div align="center">
  <img src="./banner.svg" alt="Welcome Banner" width="600" />
</div>

<div align="center">

# 👋 Diorde Lucas

**Desenvolvedor Full Stack | Java/Spring Boot + React**

🏢 Desenvolvedor @ **Suco Prat's** · Sócio-Desenvolvedor @ **MPG Sistemas**  
🎓 Sistemas de Informação (UNIPAR) · 📍 Paranavaí – PR, Brasil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/george-manganelli/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:georgelucas.manganelli@gmail.com)

</div>

---

## 🎯 Sobre mim

Desenvolvedor full stack trabalhando com **Java/Spring Boot** no backend e **React** no frontend. Na **Suco Prat's**, desenvolvo formulários e processos no **TOTVS Fluig** para o Departamento Agrícola, integrações com o **PIMS** e automações com **n8n** e **Python** (alimentação de datasets e relatórios enviados no WhatsApp a partir de webhooks do Fluig), além de dar suporte técnico via GLPI. Na **MPG Sistemas**, sou sócio e desenvolvo soluções web para clientes.

Gosto de transformar processos manuais (papel, planilha, retrabalho) em sistemas simples de usar no dia a dia de quem está na operação.

---

## 💼 Experiência

### **Suco Prat's** · Desenvolvedor de Software

#### 📱 Projetos TOTVS Fluig

**📓 Caderno Digital**
- Formulário mobile para registro de atividades e ocorrências de campo, organizado por agrupamento de fazendas e safra
- Controle de status das ocorrências (Não Solucionado / Solucionado / Cancelado / Prorrogado) com data de resolução e aviso visual de atraso
- Evidência fotográfica pela câmera (web e mobile) e filtros dinâmicos por status e tipo de atividade
- Relatório enviado automaticamente no WhatsApp (webhook Fluig → n8n → Python)

**👷 Apontamento Manual**
- Apontamento diário de atividades das equipes de campo, com tabela pai-filho por funcionário e controle de presença/ausência
- Motivos de ausência (atestado, falta, férias etc.) com anexo de foto
- Registro de fazenda, operação, centro de custo e horas com cálculo automático; preenchimento em massa para equipes grandes
- Funciona online e offline
- **Integração com o PIMS MC**: os dados vão via workflow para uma tabela temporária, são validados e depois integrados à tabela oficial
- Relatório do apontamento enviado automaticamente no WhatsApp (webhook Fluig → n8n → Python)

**💧 Cadastro de Ponto de Captação de Água**
- Cadastro centralizado dos pontos de captação (poços) das fazendas do Departamento Agrícola
- Base para o controle de outorgas e consumo de água

**🔎 Vistoria de Ponto de Captação de Água**
- Registro das vistorias de cada ponto: data, leitura do hidrômetro, situação, foto e observações
- Acompanhamento do volume consumido no período e do vencimento da outorga
- Substitui o controle de vazão que era feito em planilha Excel, trazendo os dados para o Fluig de forma estruturada

#### 🔧 Integrações & Automações (n8n)

- **CTA Smart → PIMS MC**: integração dos registros de abastecimento da frota
- **Alimentação de datasets**: fluxos que consultam o banco de dados e mantêm os datasets atualizados automaticamente, sem carga manual
- **Relatórios automáticos no WhatsApp**: ao finalizar um registro no **Caderno Digital** ou no **Apontamento Manual**, o Fluig dispara um **webhook** para o n8n, que gera o relatório com **Python** e envia direto no WhatsApp dos responsáveis, sem nenhuma ação manual

---

### **MPG Sistemas** · Sócio-Desenvolvedor

Desenvolvimento de soluções web para clientes, em sociedade com Matheus e Pedro.

- APIs REST com **Java/Spring Boot** e persistência em **PostgreSQL**
- **MPG Pátio**: sistema web de gestão de pátio e fila de carregamento para a indústria, com acompanhamento do status de cada carga e avisos automáticos aos motoristas pelo WhatsApp
- **Sistema Revisional Bancário Web**: análise de contratos bancários, em migração para Java/Spring Boot

---

## 🛠️ Stack

<div align="center">

| Categoria | Tecnologias |
|-----------|-------------|
| **Backend** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) |
| **Banco de dados** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) |
| **BPM & Automação** | ![TOTVS Fluig](https://img.shields.io/badge/TOTVS%20Fluig-0066CC?style=for-the-badge) ![n8n](https://img.shields.io/badge/n8n-EB6607?style=for-the-badge&logo=n8n&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-6366F1?style=for-the-badge) |
| **Suporte & BI** | ![GLPI](https://img.shields.io/badge/GLPI-D32F2F?style=for-the-badge) ![Chatwoot](https://img.shields.io/badge/Chatwoot-3B4A5C?style=for-the-badge) ![Metabase](https://img.shields.io/badge/Metabase-509EE3?style=for-the-badge&logo=metabase&logoColor=white) |
| **Ferramentas** | ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) |

</div>

---

## 🚀 Projeto em destaque

### 🍽️ [SigRest – Sistema de Gestão para Restaurantes](https://github.com/diordelucas/sigrest)
Sistema web com módulos de pedidos, estoque, clientes e financeiro.  
**Stack:** Java/Spring Boot · React · PostgreSQL

---

## 🎓 Formação

**Bacharelado em Sistemas de Informação** – UNIPAR (conclusão prevista: 2026)

---

## 📊 GitHub

<div align="center">

![GitHub Stats](https://github-stats-extended.vercel.app/api?username=diordelucas&show_icons=true&theme=midnight-purple&bg_color=0d1117&title_color=6366F1&text_color=58a6ff&icon_color=6366F1&border_color=30363d)
![Top Languages](https://github-stats-extended.vercel.app/api/top-langs/?username=diordelucas&layout=compact&theme=midnight-purple&bg_color=0d1117&title_color=6366F1&text_color=58a6ff&border_color=30363d)

![Atividade](https://github-readme-activity-graph.vercel.app/graph?username=diordelucas&theme=github-dark&bg_color=0d1117&color=6366F1&line=6366F1&point=58a6ff&hide_border=true)

![Profile Views](https://komarev.com/ghpvc/?username=diordelucas&color=6366F1&style=flat-square)

</div>
