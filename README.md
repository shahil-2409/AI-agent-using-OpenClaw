# AI-agent-using-OpenClaw
Building a personal AI agent using OpenClaw on your local setup.


### 📌 Prerequisites
- Windows system with WSL installed
- Ubuntu (WSL)
- Telegram account

  
⚙️ Install OpenClaw

Run the following command in your Ubuntu (WSL) terminal:

<pre> ```bash curl -fsSL https://openclaw.ai/install.sh | bash ``` </pre>

For more details, refer to the official website: https://openclaw.ai/


🤖 Choose AI Model

During the setup wizard:

- Select OpenAI as your model provider
- Choose the OAuth login option for authentication


💬 Set Up Telegram Bot
1. Open Telegram
2. Search for @BotFather
3. Start the chat and run:

<pre> ```bash /newbot ``` </pre>
4. Follow the prompts:
  - Provide a name for your bot
  - Set a username (must end with bot)
  - Copy and save the Bot Token

▶️ Launch OpenClaw Agent

Start the OpenClaw agent using the TUI (Terminal UI)

🔗 Connect Telegram to OpenClaw
- Open Telegram and search for your bot
- Start the bot by sending:

<pre> ```bash /start ``` </pre>

- Go back to your terminal:
- The agent will display pairing instructions
- Copy the pairing code/details
- Paste them into the OpenClaw TUI to complete the connection


✅ You're All Set!

Your OpenClaw agent is now connected to Telegram 🎉

You can start chatting with it directly from Telegram.

💡 Notes
- The agent runs locally on your machine via WSL
- Telegram acts as a simple interface to interact with your AI agent
- You can extend this setup with more integrations and workflows
