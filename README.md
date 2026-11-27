# 🌐 CONECT@ — Sistema de Gestão de Chamados (NOC)

Sistema web full-stack desenvolvido para centralizar, automatizar e otimizar o fluxo de abertura, acompanhamento, relatório e gestão de incidentes de infraestrutura e links de rede no **Centro de Operações de Rede (NOC)** da Divisão de Redes do **Ministério Público do Estado do Pará (M.P.P.A.)**[cite: 1, 4].

---

## 📋 Sobre o Projeto

O **CONECT@** substitui controles manuais e dispersos por uma plataforma integrada com banco de dados relacional, permitindo à equipe técnica registrar ocorrências com agilidade, vincular provedores e localidades afetadas, gerar textos padronizados para acionamento externo e acompanhar métricas operacionais em tempo real[cite: 1, 4].

---

## 🚀 Principais Funcionalidades

* **Autenticação e Controle de Acesso (RBAC):** Login seguro via tokens **JWT** com distinção de perfis (`ADMIN` e `USER`), restringindo rotas administrativas como a gestão de usuários.
* **Painel Dashboard:** Visão consolidada e indicadores operacionais dos chamados em aberto, em andamento e concluídos.
* **Abertura de Chamados:** Fluxo estruturado para registro de incidentes, associação direta com localidades, provedores e técnicos responsáveis, além de automação na geração de mensagens de acionamento.
* **Relatório de Chamados:** Histórico completo com filtros para consulta, auditoria e acompanhamento de ocorrências.
* **Cadastros Relacionais Integrados:**
  * **Provedores:** Gestão de operadoras, e-mails de suporte e contatos operacionais.
  * **Localidades:** Cadastro de promotorias, sedes e regiões vinculadas a múltiplos provedores (relação *N:N*).
  * **Equipe Técnica:** Controle de técnicos de campo, contatos e localidades base de atendimento (relação *1:N*).
* **Gestão de Usuários:** Criação e administração de credenciais de acesso ao sistema (exclusivo para administradores).

---

## 🛠️ Stack Tecnológica

### Frontend
* **React.js** (v18+) & **Vite**
* **React Router DOM** (v6) — Roteamento SPA e proteção de rotas
* **CSS3 Modularizado** — Layout responsivo com barra lateral (`Sidebar`) retrátil e cabeçalho dinâmico

### Backend
* **Python 3** & **Flask**
* **Flask-SQLAlchemy** & **Flask-Migrate** — ORM e versionamento de esquema
* **Flask-CORS** — Integração segura entre cliente e API
* **PyJWT** & **Werkzeug Security** — Autenticação baseada em tokens e criptografia de senhas (`scrypt`)

### Banco de Dados
* **PostgreSQL** (`opredes`) — Persistência relacional com integridade referencial



## 📂 Estrutura do Projeto
