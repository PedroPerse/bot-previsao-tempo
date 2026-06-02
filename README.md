# Bot Previsão do Tempo ⛅

Automação que busca a previsão do tempo diária e envia automaticamente via WhatsApp Web.

Captura mínima, máxima e detalhes por hora para a cidade configurada, e envia a mensagem para um contato ou grupo no WhatsApp — tudo sem precisar abrir o celular.

---

## O que faz

- Busca a previsão do dia via API [wttr.in](https://wttr.in) (gratuita, sem cadastro)
- Extrai temperatura mínima, máxima e detalhes a cada 3 horas
- Abre o WhatsApp Web via Playwright e envia a mensagem para o contato ou grupo configurado
- Salva a sessão do WhatsApp localmente — o QR Code só precisa ser escaneado uma vez
- Gera logs e screenshot de confirmação a cada envio

**Exemplo de mensagem enviada:**
```
🌤 Previsão do tempo — São Paulo
📅 01/06/2026 (Domingo)

🌡 Mínima: 13°  |  Máxima: 22°

⏱ Por hora:
00h ⛅ 15°  Parcialmente nublado
03h ⛅ 14°  Parcialmente nublado
06h ⛅ 13°  Parcialmente nublado
09h ⛅ 17°  Parcialmente nublado
12h ☀️ 21°  Ensolarado
15h 🌦️ 21°  Chuva próxima isolada
18h ⛅ 16°  Parcialmente nublado
21h ☁️ 15°  Nublado

🤖 Bot Previsão
```

---

## Pré-requisitos

- Python 3.10+
- Conta no WhatsApp (com acesso ao WhatsApp Web)

---

## Instalação

```bash
git clone https://github.com/PedroPerse/bot-previsao-tempo.git
cd bot-previsao-tempo
python -m pip install -r requirements.txt
python -m playwright install chromium
```

---

## Configuração

Copie o arquivo de exemplo e preencha:

```bash
cp .env.example .env
```

Edite o `.env`:

```env
CIDADE=São Paulo
CONTATO_WHATSAPP=Nome do Contato ou Grupo
```

> O nome do contato ou grupo deve ser exatamente igual ao que aparece no WhatsApp.

---

## Como usar

**Primeira execução** — o WhatsApp Web vai abrir para escanear o QR Code:

```bash
python main.py
```

Após escanear, a sessão fica salva em `storage/browser_profile/`. Nas próximas execuções o bot abre direto, sem QR.

**Execuções seguintes:**

```bash
python main.py
```

---

## Agendamento automático (Windows)

Para o bot rodar todo dia em um horário fixo, execute o arquivo abaixo como **Administrador**:

```
agendar_tarefa.bat
```

Isso registra a tarefa no Agendador de Tarefas do Windows (padrão: todos os dias às 06:00).

Para o PC acordar automaticamente no horário: Agendador de Tarefas → tarefa `Bot Previsao Tempo` → aba **Condições** → marcar **"Acordar o computador para executar esta tarefa"**.

Para remover o agendamento:

```bash
schtasks /delete /tn "Bot Previsao Tempo" /f
```

---

## Estrutura do projeto

```
bot_previsao_tempo/
├── main.py                  # Entry point
├── run.bat                  # Wrapper para o Agendador do Windows
├── agendar_tarefa.bat       # Registra a tarefa agendada
├── requirements.txt
├── .env.example
└── bot/
    ├── config.py            # Configurações via variáveis de ambiente
    ├── logger.py            # Logger com saída em arquivo e console
    ├── previsao_bot.py      # Orquestrador principal
    └── modules/
        ├── weather.py       # Cliente da API wttr.in
        └── whatsapp.py      # Envio via WhatsApp Web (Playwright)
```

---

## Tecnologias

- **Python 3.10+**
- **Playwright** — automação do WhatsApp Web
- **Requests** — consumo da API wttr.in
- **python-dotenv** — configuração via `.env`
