# Agents Graph

Plugin local de desenvolvimento com especificações ONP e visualização de agentes especializados no Codex e no Claude Code. A conversa conduz as decisões e o painel acompanha a hierarquia, o uso e o cadastro.

## Requisitos

Node.js 22+, npm, Git e o CLI autenticado do cliente escolhido. Use `uv` se quiser provisionar Graphify. Os comandos abaixo executam em Linux e PowerShell no Windows. O painel e o CLI devem rodar no mesmo ambiente do projeto.

## Instalação em um comando

Na raiz do projeto em que você quer usar o plugin, execute:

```bash
npm exec --yes --package="https://github.com/carlitomurta/agents-graph/releases/download/v0.1.1/agents-graph-0.1.1.tgz" -- agents-graph install codex
```

Use `install claude` para Claude Code ou `install codex claude` para os dois. O comando instala o plugin pelo CLI escolhido e prepara a constituição ONP e os agentes no projeto. O pacote é guardado em uma pasta do perfil para o marketplace local continuar acessível após o npm limpar o cache. No Claude Code, a instalação usa o escopo local do projeto.

Abra uma nova sessão e peça “abra o painel de agentes”. No Codex, revise os hooks em `/hooks` ou nas configurações do aplicativo. Para incluir Graphify no mesmo comando, acrescente `--graphify`. A seleção de skills e as autorizações do cliente continuam no painel ou no próprio cliente.

O npm baixa o pacote da [release v0.1.1](https://github.com/carlitomurta/agents-graph/releases/tag/v0.1.1) durante o comando.

Este repositório distribui os pacotes versionados do Agents Graph. O plugin e seus arquivos de execução estão no pacote da release.
