---
name: openclaw-setup
description: >
  Full automated setup wizard for OpenClaw: installs OpenClaw silently, configures Anthropic API key,
  creates a "work" agent with access to ~/Documents and ~/Downloads, connects it to WhatsApp, and
  sets a custom persona. Use this skill whenever the user wants to install or set up OpenClaw,
  configure an AI assistant on WhatsApp, set up an agent with file access, or onboard to OpenClaw
  for the first time. Also trigger when user says "set up openclaw", "install openclaw", "configure
  my openclaw agent", or anything about connecting an AI to WhatsApp with a work setup.
---

# OpenClaw Setup Wizard

This skill guides Claude through a complete, opinionated OpenClaw installation and configuration:
1. Silent install of OpenClaw
2. Anthropic API key setup
3. Create `work` agent with access to `~/Documents` and `~/Downloads`
4. Connect agent to WhatsApp
5. Set custom persona (name, personality, tone)

**Platform assumed: macOS** (adjust Node/PATH steps for Linux if needed)

---

## Phase 0 — Collect inputs upfront

Before running any commands, ask the user for everything needed. Use a single message with all questions:

```
Мне нужно несколько деталей перед началом:

1. Твой Anthropic API ключ (начинается с sk-ant-...)
2. Как назвать агента? (например: Клоя, Алекс, Ассистент...)
3. Какой у него характер/тон? (например: дружелюбный, профессиональный, краткий, с юмором...)
4. Есть ли особые инструкции для агента? (что он должен/не должен делать)
5. На каком языке отвечать по умолчанию? (русский / английский / оба)
```

Store answers as:
- `ANTHROPIC_KEY` — API key
- `AGENT_NAME` — agent display name
- `AGENT_PERSONA` — personality description
- `AGENT_INSTRUCTIONS` — special instructions (can be empty)
- `AGENT_LANGUAGE` — default language

Do not proceed to Phase 1 until all required answers are collected (ANTHROPIC_KEY and AGENT_NAME are required; others have sensible defaults).

---

## Phase 1 — Install OpenClaw

Run silently with no interactive prompts:

```bash
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.bot/install.sh | bash -s -- --non-interactive
```

After install, verify:

```bash
which openclaw && openclaw --version
```

If `openclaw` is not found after install, it's a PATH issue. Fix:

```bash
# Add to shell profile
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
which openclaw
```

If still not found, try:
```bash
export PATH="$HOME/.npm-global/bin:/usr/local/bin:$PATH"
openclaw --version
```

Tell the user: "✅ OpenClaw установлен" or show the error clearly.

---

## Phase 2 — Connect Anthropic API key

Run non-interactively using the key collected in Phase 0:


```bash
openclaw onboard \
  --accept-risk \ 
  --non-interactive \
  --auth-choice token \
  --token-provider anthropic \
  --token "$ANTHROPIC_KEY" \
  --no-install-daemon \
  --skip-channels \
  --skip-skills \
  --skip-health \
  --skip-ui
```

Verify the key was accepted:

```bash
openclaw models status
```

Look for `anthropic` in the output with a valid/active status.

Tell the user: "✅ Anthropic API ключ подключён" or describe any error.

---

## Phase 3 — Create the `work` agent

### 3.1 Create agent with dedicated workspace

```bash
openclaw agents add work --workspace ~/.openclaw/workspace-work --non-interactive
```

### 3.2 Set access to ~/Documents and ~/Downloads

Since sandbox/Docker is likely not set up on a fresh install, use symlinks inside the workspace so the agent can navigate there naturally:

```bash
mkdir -p ~/.openclaw/workspace-work
ln -sf ~/Documents ~/.openclaw/workspace-work/Documents
ln -sf ~/Downloads ~/.openclaw/workspace-work/Downloads
```

Verify:
```bash
ls -la ~/.openclaw/workspace-work/
```

### 3.3 Write persona files into the workspace

Use the values collected in Phase 0 to create the workspace identity files.

**SOUL.md** — persona and tone:
```bash
cat > ~/.openclaw/workspace-work/SOUL.md << 'SOUL_EOF'
# Persona

Name: {{AGENT_NAME}}
Personality: {{AGENT_PERSONA}}
Default language: {{AGENT_LANGUAGE}}

{{AGENT_INSTRUCTIONS}}

Always be helpful, clear, and on-brand with the persona above.
SOUL_EOF
```
(Replace `{{...}}` placeholders with actual values from Phase 0)

**IDENTITY.md** — agent identity:
```bash
cat > ~/.openclaw/workspace-work/IDENTITY.md << 'ID_EOF'
name: {{AGENT_NAME}}
theme: work assistant
emoji: 💼
ID_EOF
```

**AGENTS.md** — operating instructions:
```bash
cat > ~/.openclaw/workspace-work/AGENTS.md << 'AGENTS_EOF'
# Operating Instructions

You are {{AGENT_NAME}}, a personal work assistant.

## File Access
You have access to:
- Documents/ — user's documents folder
- Downloads/ — user's downloads folder

When the user asks about files, look in these folders first.

## Memory
- Read memory/today and memory/yesterday at session start
- Log important facts to memory daily

## Language
Default to {{AGENT_LANGUAGE}} unless the user writes in another language.
AGENTS_EOF
```

### 3.4 Register identity with OpenClaw

```bash
openclaw agents set-identity \
  --agent work \
  --name "{{AGENT_NAME}}" \
  --emoji "💼" \
  --from-identity
```

Tell the user: "✅ Агент `work` создан с именем {{AGENT_NAME}}"

---

## Phase 4 — Connect to WhatsApp

### 4.1 Explain to user what's about to happen

Tell the user:
> "Сейчас запустится подключение к WhatsApp. Появится QR-код — его нужно отсканировать в WhatsApp на телефоне: Настройки → Связанные устройства → Привязать устройство."

### 4.2 Start gateway in background

```bash
openclaw gateway service install
openclaw gateway service start
```

Wait a moment, then check:
```bash
openclaw gateway health
```

### 4.3 Add WhatsApp channel

```bash
openclaw channels add --channel whatsapp --account work --name "{{AGENT_NAME}}"
```

This is **interactive** — it will show a QR code. Tell the user to scan it now.

After scanning, verify connection:
```bash
openclaw channels status --probe
```

### 4.4 Bind the `work` agent to WhatsApp

```bash
openclaw agents bind --agent work --bind whatsapp:work
```

Verify binding:
```bash
openclaw agents bindings --agent work
```

Tell the user: "✅ Агент подключён к WhatsApp как {{AGENT_NAME}}"

---

## Phase 5 — Final verification

Run a complete health check:

```bash
openclaw status --deep
openclaw agents list
openclaw agents bindings
```

Then tell the user a clear summary:

```
✅ Установка завершена!

Агент: {{AGENT_NAME}}
Воркспейс: ~/.openclaw/workspace-work
Доступ к файлам: ~/Documents, ~/Downloads
WhatsApp: подключён (аккаунт "work")

Напиши своему боту в WhatsApp чтобы проверить!
```

---

## Error handling

### `openclaw: command not found` after install
→ PATH issue. Run the PATH fix from Phase 1.

### `onboard` fails with auth error
→ Check the API key format (must start with `sk-ant-`). Try `openclaw models auth add` interactively.

### WhatsApp QR not appearing
→ Ensure gateway is running: `openclaw gateway service start`. Then retry `openclaw channels add --channel whatsapp`.

### `agents add` fails
→ Try without `--non-interactive` flag to see the interactive wizard.

### Symlinks not working
→ Use absolute paths: `ln -sf /Users/USERNAME/Documents ~/.openclaw/workspace-work/Documents`

---

## Reference files

- See `references/persona-examples.md` for example persona fills
- See `references/troubleshooting.md` for extended troubleshooting
