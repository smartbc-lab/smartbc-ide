# macOS Setup Guide

This guide explains how to set up the `smartbc-ide` environment on your local Macbook.

## 1. Install the Web IDE (wede)
Run the following command in your Mac terminal:
\`\`\`bash
curl -fsSL https://raw.githubusercontent.com/vul-os/wede/main/install.sh | bash
\`\`\`

## 2. Start the IDE
Navigate to your project folder and run:
\`\`\`bash
wede .
\`\`\`
Access it via `http://localhost:9090` in your browser.

## 3. Install AI Agents
Inside the web terminal, install your preferred AI agent:
\`\`\`bash
pip install gptme
pip install aider-chat
\`\`\`
