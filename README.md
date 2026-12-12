# 🤖 Sul Jobs Scout — Bot de vagas da Gupy para SC, RS e PR

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![CI](https://github.com/opablodantas/vagas-gupy-zn-sul-telegram-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/opablodantas/vagas-gupy-zn-sul-telegram-bot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 O que é isso?

Um robô que acompanha as vagas publicadas na **Gupy** nos três estados da **Região Sul** e envia cada vaga nova para o grupo do Telegram do respectivo estado:

| Estado | Grupo (variável) |
|--------|------------------|
| Santa Catarina | `CHAT_ID_SC` |
| Rio Grande do Sul | `CHAT_ID_RS` |
| Paraná | `CHAT_ID_PR` |

Ele roda sozinho no **GitHub Actions** a cada 10 minutos, sem precisar de um computador ligado (ou em loop no seu computador, se preferir). É a versão para o Sul do [São Paulo Jobs Scout](https://github.com/opablodantas/vagas-gupy-sp-telegram-bot), com o mesmo motor.

---

## 🧩 Exemplo de mensagem

```
🎯 VAGA GUPY - SANTA CATARINA!

💼 Vaga: Analista de Dados Pleno
🏢 Empresa: Empresa X
📍 Local: Florianópolis - Santa Catarina
💻 Modelo: Híbrido
📄 Tipo: Efetivo
♿ PCD: Não informado
📅 Data: 12/12/2026 às 14:32

🔗 Clique aqui para se candidatar na plataforma
```

---

## 🧠 Como funciona

- Consulta a mesma API que o portal da Gupy usa (`portal.gupy.io/api/job-search/jobs`), filtrando por estado, das vagas mais recentes para as mais antigas.
- Para quando encontra 20 vagas seguidas já enviadas: daí para trás, tudo já foi enviado.
- Registra cada vaga **só depois** que o Telegram confirma o envio, então nenhuma vaga se perde.
- Respeita o limite de mensagens do Telegram (até ~17 por minuto, com espera automática quando o Telegram pede).
- Na primeira execução com a memória vazia, registra as vagas atuais **sem enviar**, para não lotar os grupos.
- Se a Gupy mudar a API ou bloquear, a execução falha com uma mensagem clara e o GitHub avisa por e-mail.

---

## ☁️ Rodar sem computador ligado (GitHub Actions + Supabase)

O workflow `.github/workflows/buscar-vagas.yml` roda `python app.py --uma-vez` a cada 10 minutos.
A memória das vagas enviadas fica no **Supabase** (tabela `vagas_enviadas`, compartilhada com o bot de SP e separada pela coluna `bot`).

1. **Supabase:** em *Project Settings → API Keys*, copie a **URL do projeto** e uma **secret key** (`sb_secret_...`).
2. **GitHub:** em *Settings → Secrets and variables → Actions*, crie os segredos:

| Segredo | Valor |
|---------|-------|
| `TELEGRAM_TOKEN` | Token do bot (BotFather) |
| `CHAT_ID_SC`, `CHAT_ID_RS`, `CHAT_ID_PR` | ID de cada grupo (ex.: `-100...`) |
| `SUPABASE_URL` | `https://<projeto>.supabase.co` |
| `SUPABASE_SECRET_KEY` | A secret key do Supabase |

3. Na aba **Actions**, abra *Buscar vagas* e clique em **Run workflow** para testar.
4. **Desligue o bot do seu computador** depois disso, para os dois não enviarem as mesmas vagas.

Sem os segredos, o workflow apenas pula a busca. Um estado sem `CHAT_ID_*` configurado também é pulado.

> A primeira execução na nuvem só registra as vagas atuais. As vagas novas começam a chegar a partir da segunda.

---

## 💻 Rodar no seu computador

```bash
git clone https://github.com/opablodantas/vagas-gupy-zn-sul-telegram-bot
cd vagas-gupy-zn-sul-telegram-bot
python -m venv venv
source venv/bin/activate        # no Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # e preencha o token e os IDs dos grupos
python app.py                   # loop a cada 5 minutos (Ctrl+C para parar)
python app.py --uma-vez         # uma busca e termina
```

Sem as variáveis do Supabase no `.env`, o bot usa o arquivo local `vagas_gupy.db`.

---

## 🧪 Testes

```bash
pip install -r requirements-dev.txt
pytest -q
ruff check .
```

---

## 📁 Estrutura do projeto

```
.
├── app.py                 # Regiões (SC, RS, PR) e modos loop / --uma-vez
├── gupy.py                # Consulta a API da Gupy e monta a mensagem
├── envio_telegram.py      # Envio para o Telegram com limite de mensagens
├── armazenamento.py       # Memória das vagas: SQLite (local) ou Supabase (nuvem)
├── tests/                 # Testes automatizados
├── .github/workflows/     # CI e busca agendada
└── .env.example           # Modelo das variáveis de ambiente
```

---

## 🙏 Créditos

Inspirado no trabalho de **[Lucas Nunes](https://github.com/lucasnunestrabalho99-sudo)**: [telegram-vagas-gupy-bot](https://github.com/lucasnunestrabalho99-sudo/telegram-vagas-gupy-bot).

## 📄 Licença

MIT
