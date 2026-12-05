<p align="center">
  <img src="assets/rd7-icon.png" alt="Logo do RD7 Manager GIT" width="112" />
</p>

<h1 align="center">RD7 Manager GIT + RD7HDD</h1>

<p align="center">
  <strong>Aplicativo desktop nativo para Windows (Rust + Tauri v2) que reúne gerenciamento completo do GitHub, disco virtual RD7HDD no Telegram, editor de código, Universal Builder e servidor MCP para agentes de IA.</strong>
</p>

<p align="center">
  <a href="https://rd7managergit.discloud.dev"><strong>Site Oficial</strong></a> ·
  <a href="https://github.com/RD7Void/RD7-Manager-GIT/releases/latest"><strong>Última Release (v1.1.5)</strong></a> ·
  <a href="LICENSE">Licença MIT</a>
</p>

---

## Baixar para Windows (Sempre Atualizado)

| Pacote | Download Direto |
| --- | --- |
| **Instalador Windows (Recomendado)** | [RD7-Manager-GIT-Setup.exe](https://github.com/RD7Void/RD7-Manager-GIT/releases/latest/download/RD7-Manager-GIT-Setup.exe) |
| **Executável Portátil** | [RD7-Manager-GIT.exe](https://github.com/RD7Void/RD7-Manager-GIT/releases/latest/download/RD7-Manager-GIT.exe) |
| **Verificação de Integridade** | [SHA256SUMS.txt](https://github.com/RD7Void/RD7-Manager-GIT/releases/latest/download/SHA256SUMS.txt) |

> O instalador encerra e remove versões anteriores automaticamente (preservando sua sessão e configurações), cria atalho na Área de Trabalho, ativa a inicialização com o Windows e inclui o WebView2 offline e o instalador do WinFsp.

---

## Novidades da Versão Atual (v1.1.5)

- **Chave de Autorização exclusiva por máquina (HWID)**: validação direta via HTTPS antes de liberar o acesso ao RD7HDD e ao GitHub, impedindo compartilhamento não autorizado da chave.
- **RD7HDD organizado por pastas**: navegue pelos seus arquivos no Telegram com estrutura de pastas e breadcrumb espelhando o HD virtual (`Z:\`), montagem priorizada ao abrir e limpeza rápida de cache/fila pendente.
- **Interface Glass translúcida e fluida**: cards e sidebar translúcidos com `backdrop-blur` exibindo o fundo animado `GhostFibers`, animações nos botões, zero travamentos ("Not Responding") e versão instalada dinâmica.
- **API Local e MCP com prompt pronto**: conecte ChatGPT, Claude, Cursor, Codex ou Antigravity em 1 clique copiando o prompt pronto na aba **API e MCP**.

---

## Recursos Principais

- **RD7HDD**: conecte seu Telegram por QR code ou telefone, escolha nome e letra da unidade e monte seu armazenamento como disco local no Windows Explorer (capacidade virtual exibida de 1 PiB; disponibilidade depende do Telegram e da rede).
- **GitHub Workspace**: gerencie repositórios públicos e privados, edite arquivos remotos, clone projetos e publique releases com binários.
- **Editor de Código & Universal Builder**: destaque de sintaxe, auto-save, preview Markdown e detecção/compilação automática para Rust, Node/TS, Python, Go, C++, .NET e Flutter.
- **API Local & MCP (`127.0.0.1:4770/mcp`)**: controle o painel diretamente por agentes de IA via HTTP JSON-RPC 2.0 ou REST.

---

## Suporte e Licença

[Abra uma issue](https://github.com/RD7Void/RD7-Manager-GIT/issues) informando a versão do RD7, a versão do Windows e os passos para reproduzir.

Desenvolvido por **[RD7Void](https://github.com/RD7Void)** · [Licença MIT](LICENSE).