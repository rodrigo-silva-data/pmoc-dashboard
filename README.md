# PMOC Dashboard

**Web app multiusuário para gestão de manutenção preventiva (PMOC) de ~148 clientes, distribuídos entre equipes regionais.**

`Google Apps Script` `Google Sheets` `HTML/CSS/JS`

> Ferramenta de uso interno. Este repositório apresenta o case; código e dados da empresa não são publicados.

---

## Problema
O PMOC (Plano de Manutenção, Operação e Controle) é obrigatório para sistemas de climatização. Com ~148 clientes e várias equipes, o controle em planilhas separadas gerava:
- visitas preventivas atrasadas sem alerta
- nenhuma visão consolidada por equipe/cliente
- retrabalho para montar relatório gerencial

## Solução
Web app em Google Apps Script com login Google, uma fonte única de dados e visão por perfil:
- Agenda de preventivas por cliente e por equipe
- Status (em dia / a vencer / atrasado) com destaque visual
- Painel gerencial consolidado
- Acesso multiusuário com cada equipe vendo o que lhe cabe

## Arquitetura

```mermaid
flowchart LR
    U[Analistas e supervisores<br/>login Google] --> W[Web App<br/>Apps Script HtmlService]
    W --> S[(Google Sheets<br/>base de clientes e visitas)]
    W --> D[Painel gerencial]
```

## Autor
Rodrigo Silva · [LinkedIn](https://www.linkedin.com/in/rodrigosilva-ops)
