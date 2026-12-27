# Rotação de vídeos grátis

Quando o limite grátis de vídeo acaba, gira para a próxima ferramenta grátis da lista, uma conta por plataforma, sem criar contas extras para fugir do limite.

## Ordem de rotação

1. **Vidu** (grátis) — cenas de novelinha com personagens de referência, áudio com diálogo, clipes de 3 a 16 segundos
2. **Kling** (grátis) — personagens guardados no Elements, clipes de até 30 segundos
3. **AIVeed** — 200 créditos grátis no cadastro, sem cartão e sem marca d'água, 12 modelos num só saldo, Gemini Omni mantém o mesmo personagem entre episódios
4. **Google Flow** — 50 créditos grátis por dia, clipes de 4 a 8 segundos
5. **Dreamina** — 120 créditos grátis por dia
6. **PixVerse** — 30 créditos grátis por dia + 60 para começar
7. **Wan** — créditos diários de check-in
8. **Krea** — cerca de 2 vídeos curtos por dia
9. **Leonardo** — 150 tokens grátis por dia

## Regras

- Uma só conta em cada plataforma, girando entre plataformas diferentes.
- Nunca criar várias contas no mesmo serviço só para fugir do limite: isso pode bloquear todas as contas e apagar os projetos.
- Avisar quando um clipe sair com marca d'água — o plano grátis da maioria marca o vídeo, e o do Vidu não pode ser usado para monetizar.

## Como instalar

### No Claude Code (no PC)

Copie a pasta `rotacao-videos-gratis` para:

- Windows: `C:\Users\SEU-NOME\.claude\skills\`
- Mac: `~/.claude/skills/`

Feche o Claude Code e abra de novo.

### No Antigravity (no PC)

É o mesmo arquivo, não muda nada dentro dele. Copie a pasta `rotacao-videos-gratis` para um destes lugares:

- Para valer em todos os projetos: `~/.gemini/config/skills/`
- Para valer só num projeto: `<projeto>/.agents/skills/`

No Windows o `~` é `C:\Users\SEU-NOME`. Depois abra uma conversa nova, ou rode `/skills reload` no terminal do Antigravity. Para usar de propósito, digite `/rotacao-videos-gratis`.

### No Muse

Já está instalado no cloud da Malia, em `~/workspace/custom-skills/rotacao-videos-gratis/`.

## Publicar no GitHub

1. Entre em [github.com](https://github.com) e crie um repositório novo chamado `rotacao-videos-gratis` (público).
2. Suba os arquivos deste pacote (o `README.md` e a pasta `rotacao-videos-gratis`) pelo botão "Add file" > "Upload files".
3. Pronto: o link do repositório serve para instalar a skill em qualquer lugar com `npx skills add <seu-usuario>/rotacao-videos-gratis` ou copiando a pasta.
