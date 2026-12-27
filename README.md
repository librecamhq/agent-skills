# LibreCam agent skills

Skills for contractors who build their own software with Claude Code or Codex. LibreCam is the crew camera, and your agent builds everything else around it.

| Skill | What your agent does with it | Plan |
| --- | --- | --- |
| [librecam-company-backend-stack](librecam-company-backend-stack.md) | Builds a company backend: Google Sheets as the CRM, LibreCam as the camera, Cloudflare R2 for backups | Every plan; some steps use Pro |
| [librecam-connect-your-coding-agent](librecam-connect-your-coding-agent.md) | Connects Claude Code or Codex to your jobs and photos | Every plan |
| [librecam-crew-camera-in-your-app](librecam-crew-camera-in-your-app.md) | Adds a "Take photos" button to your own app | Every plan |
| [librecam-job-dashboard](librecam-job-dashboard.md) | Builds an office screen with live job photos | Pro |

## Install

Each file is one complete skill. Paste this into Claude Code or Codex, with the skill you want:

> Install https://raw.githubusercontent.com/librecamhq/agent-skills/main/librecam-company-backend-stack.md as a skill named librecam-company-backend-stack. Show me what it says before you use it.

To install one by hand, save the file as `SKILL.md` in a folder with the skill's name, inside your agent's skills folder.

## Use one

Ask in plain words, such as "build my company a CRM in Google Sheets with our job photos linked." Your agent asks a few questions before it writes any code.

## More

- The same playbooks on the web, in English, Spanish and French: https://librecam.com/agents/playbooks
- Questions: support@librecam.com

## License

[MIT](LICENSE)
