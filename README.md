# job-assistant-skill

Universal Agent Skill for job application tracking, structured job screening, tailored resume generation, browser form filling, verification code handling, and mailbox follow-ups via MCP + WeChat Mini Program.

## Install

```bash
npx -y skills add fargoboxs-web/job-assistant-skill
```

## Prerequisites

Connect your Agent client to your personal application backend MCP server:

- **MCP URL**: `https://your-backend.example/mcp`
- **Auth**: `Authorization: Bearer $INBOX_KEY`

Once installed, ask your Agent to call `start` to verify connectivity and set up recurring check-ins according to the skill's schedule standard.
