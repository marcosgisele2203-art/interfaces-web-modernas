# Interfaces Web Modernas

Uma skill em português para criar e modernizar sites, painéis e aplicativos web com o Codex e o Claude Code. Ela cobre design responsivo, acessibilidade, funcionamento dos controles e testes dos fluxos.

## Instalação pessoal

Com o Git instalado e acesso a este repositório privado, rode os comandos da ferramenta que você usa. Para instalar nas duas, rode os dois blocos. No Windows, use Git Bash. No macOS ou Linux, use o terminal.

**Codex**

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/marcosgisele2203-art/interfaces-web-modernas.git "$HOME/.agents/skills/interfaces-web-modernas"
```

**Claude Code**

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/marcosgisele2203-art/interfaces-web-modernas.git "$HOME/.claude/skills/interfaces-web-modernas"
```

Depois, abra uma sessão na pasta de qualquer projeto. Se a sessão já estava aberta, reabra-a para carregar a skill.

## Como usar

No Codex, comece o pedido com `$interfaces-web-modernas`. No Claude Code, use `/interfaces-web-modernas`.

**Projeto novo**

> Crie o site Café do Bairro com cardápio por categoria, carrinho e retirada. Teste o fluxo no celular e no computador.

**Projeto existente**

> Modernize todas as páginas deste projeto. Mapeie as rotas, reaproveite os componentes compartilhados, preserve as funcionalidades e verifique os fluxos em celular e computador.

## Atualização

Quando houver mudanças no GitHub, atualize a cópia instalada na ferramenta que você usa.

```bash
# Codex
git -C "$HOME/.agents/skills/interfaces-web-modernas" pull --ff-only

# Claude Code
git -C "$HOME/.claude/skills/interfaces-web-modernas" pull --ff-only
```

Cada computador ou ambiente remoto tem sua própria instalação.
