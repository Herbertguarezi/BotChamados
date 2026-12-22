# Bot Telegram — Automação de OS Positivo

Recebe mensagens no Telegram e faz duas coisas:

1. **OS:** com uma lista de números de OS (um por linha), marca cada uma como
   **"Em Atendimento"** no portal e responde com o **PDF do comprovante**.
2. **Pedido de peças (`/peca`):** preenche e envia o Microsoft Forms
   "Solicitação de Atendimento PP Capital 3.0" (até 3 peças por formulário; mais que isso
   vira vários envios).

## Estrutura

```
config.py          # configurações (via .env)
browser.py         # abre o navegador, login, keep-alive e detecção de sessão caída
os_actions.py      # ações no portal: marcar em atendimento, buscar ID, baixar PDF
forms_actions.py   # pedido de peças: leitura da mensagem, lista de peças e preenchimento do Forms
rat_analise.py     # defeito provável: lê a RAT e pergunta ao Claude Code (opcional)
queue_worker.py    # fila sequencial (evita concorrência sobre o driver)
bot.py             # bot do Telegram
main.py            # ponto de entrada
```

## Setup

```bash
python -m venv venv
# Windows: venv\Scripts\activate | Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # preencha TELEGRAM_BOT_TOKEN, FORMS_TECNICO, FORMS_CELULAR etc.
```

## Rodando

```bash
python main.py
```

Na primeira vez (ou se a sessão cair), o Chrome abre na tela de login: faça login e
pressione ENTER no terminal. Depois disso o processo fica de pé com keep-alive. Se a sessão
cair, o bot avisa nos chats de `TELEGRAM_ALLOWED_CHAT_IDS`.

Para rodar como serviço no Windows, veja `windows-nssm.md`.

## Uso no Telegram

### OS

```
60006456321
80015024619
```

### Defeito provável (opcional, usa o Claude Code do seu plano Pro)

Com `RAT_ANALISE=true` no `.env`, depois dos PDFs o bot manda uma mensagem por OS:
"🔎 OS ... — defeito provável: ...". Depois vem a lista de números, como sempre.

- Precisa do Claude Code instalado e logado com sua conta Pro no mesmo PC do bot
  (rode `claude` uma vez no terminal e faça login). Se não estiver no PATH, aponte
  `CLAUDE_CLI` para o executável.
- Só os campos técnicos da RAT são enviados (sintoma, descrição, tipo de equipamento,
  código do material, tipo de chamado e anotações das atividades). Nome do cliente,
  endereço, contato e telefones não saem do PC.
- Conta no mesmo limite de uso do Claude que você usa no app.
- O texto do pedido ao Claude fica em `PROMPT`, no início de `rat_analise.py`.

### Pedido de peças

Mande só `/peca` (ou `/pecas`) e o bot pergunta, um passo de cada vez:
chamado → endereço → peças (uma por linha, em uma ou várias mensagens) →
backup (botões) → "Adicionar outro chamado" ou "Revisar e enviar".
O SLA é sempre o dia de hoje (no formulário: clica no campo e dá Enter; se não pegar,
digita a data de hoje). Para outra data, use o atalho de mensagem única com `sla:`.
A partir do 2º chamado aparece o botão "Mesmo endereço do anterior".
`/cancelar` encerra a qualquer momento sem enviar nada.

Atalho (opcional): dá para mandar tudo numa mensagem só, com um ou vários chamados:

```
/peca
chamado: 123456
endereco: Rua X, 10 - Bairro - Cidade - CEP
sla: 27/11           (opcional, padrão = hoje)
backup: nao          (opcional, padrão = FORMS_BACKUP_PADRAO)
comentarios: ...     (opcional)
000000000011153163	2 Unidades: BATER 3C LI-PO 3300MAH 37,62WH BMORN CBU
11161036
11173776
```

- Uma peça por linha: código + descrição (TAB, `|` ou espaço).
- A descrição vai inteira, incluindo "2 Unidades: ...".
- Peças cadastradas em `PECAS_CONHECIDAS` (em `forms_actions.py`) podem ir só com o código.
- O bot mostra um resumo e só envia depois de você tocar em **📤 Enviar** (ou **❌ Cancelar**).
- Cada envio volta com um print da tela de confirmação.

Telas do formulário: 1) técnico, celular, comentários, SLA, chamado, peça 1, backup,
"mais peças?"; 2) peças 2 e 3; 3) endereço de entrega → Enviar.
"# BotChamados" 
