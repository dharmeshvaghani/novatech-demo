# NovaTech Solutions

Demo project for the **Advanced Claude Code** course on Pluralsight.

NovaTech Solutions is a fictional tech consultancy website built with plain HTML, CSS, and JavaScript — intentionally framework-free to keep the focus on Claude Code features.

---

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- Node.js 18+
- Git
- GitHub account (for MCP integration)

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/nyisztor/novatech-demo.git
cd novatech-demo
npm install
```

### 2. Start the Dev Server

```bash
npm run dev
```

Then open: **http://localhost:3000/pages/index.html**

### 3. Launch Claude Code

```bash
# In a separate terminal
claude
```

---

## Project Structure

```
novatech-demo/
├── src/
│   ├── pages/              # HTML pages
│   │   ├── index.html      # Homepage
│   │   ├── services.html   # Services
│   │   ├── portfolio.html  # Portfolio with category filters
│   │   ├── team.html       # Team
│   │   └── contact.html    # Contact form
│   ├── css/
│   │   ├── variables.css   # Design tokens (colors, spacing, type)
│   │   ├── base.css        # Reset and global styles
│   │   ├── components.css  # Reusable component styles
│   │   └── pages/          # Per-page stylesheets
│   └── js/
│       ├── navigation.js       # Mobile nav toggle
│       ├── contact-form.js     # Form submission handling
│       ├── validation.js       # Reusable form validation utilities
│       └── portfolio-filters.js # Portfolio category filtering
├── tests/
│   ├── e2e/                # Playwright end-to-end tests
│   │   ├── navigation.spec.js
│   │   └── contact-form.spec.js
│   └── unit/               # Node.js built-in test runner
│       └── validation.test.js
├── docs/
│   ├── api-spec.md         # REST API specification (planned)
│   └── figma-spec.md       # Design reference
├── scripts/
│   └── setup-worktrees.sh  # Git worktree automation
├── .claude/
│   ├── agents/             # Subagent definitions
│   ├── skills/             # Custom agent skills
│   ├── enterprise-templates/ # Enterprise config templates
│   ├── rules/              # Custom rules for Claude
│   └── settings.json       # Hooks configuration
├── .mcp.json               # MCP server configuration
├── .eslintrc.json          # ESLint rules
├── .prettierrc             # Prettier formatting config
├── playwright.config.js    # Playwright test configuration
└── CLAUDE.md               # Project context for Claude Code
```

---

## Available Commands

Run all commands from the project root:

```bash
npm run dev           # Start local dev server on port 3000
npm run lint          # Run ESLint on src/js/
npm run lint:fix      # Auto-fix ESLint issues
npm run format        # Format all HTML, CSS, JS with Prettier
npm run format:check  # Check formatting without writing
npm run test          # Run unit tests then E2E tests
npm run test:unit     # Run unit tests (Node.js built-in runner)
npm run test:e2e      # Run Playwright E2E tests (headless)
npm run test:e2e:ui   # Run Playwright E2E tests with UI
```

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Markup     | HTML5 semantic elements             |
| Styles     | CSS3 with custom properties (BEM)   |
| Scripts    | Vanilla JavaScript — ES6 modules    |
| Testing    | Playwright (E2E) + Node test runner |
| Linting    | ESLint (eslint:recommended)         |
| Formatting | Prettier                            |
| Dev server | `serve` (npx)                       |

---

## Course Modules and Key Files

| Module | Feature                | Key Files / Paths                      |
|--------|------------------------|----------------------------------------|
| 1      | MCP Server Integration | `.mcp.json`                            |
| 2      | Subagents              | `.claude/agents/`                      |
| 3      | Git Worktrees          | `scripts/setup-worktrees.sh`           |
| 4      | Enterprise Features    | `.claude/enterprise-templates/`        |
| 5      | Agent Skills           | `.claude/skills/`                      |
| 6      | Hooks                  | `.claude/settings.json`                |

---

## Setting Up API Tokens

To use the GitHub and Figma MCP servers, configure API tokens as environment variables.

### GitHub Token

1. Go to https://github.com/settings/tokens
2. Click **Generate new token (classic)**
3. Name it `Claude Code MCP` and select scopes: `repo`, `read:org`
4. Copy the generated token

**macOS (zsh):**
```bash
echo 'export GITHUB_TOKEN=your_token_here' >> ~/.zshrc && source ~/.zshrc
```

**Linux (bash):**
```bash
echo 'export GITHUB_TOKEN=your_token_here' >> ~/.bashrc && source ~/.bashrc
```

**Windows (PowerShell):**
```cmd
setx GITHUB_TOKEN "your_token_here"
```

### Figma Token (Optional)

Required only for the Remote MCP Server (Desktop MCP uses OAuth).

1. Go to https://www.figma.com/settings → **Personal access tokens**
2. Click **Generate new token**, name it `Claude Code MCP`
3. Copy the token

**macOS (zsh):**
```bash
echo 'export FIGMA_ACCESS_TOKEN=your_token_here' >> ~/.zshrc && source ~/.zshrc
```

**Linux (bash):**
```bash
echo 'export FIGMA_ACCESS_TOKEN=your_token_here' >> ~/.bashrc && source ~/.bashrc
```

**Windows:**
```cmd
setx FIGMA_ACCESS_TOKEN "your_token_here"
```

**Verify tokens are set:**
```bash
echo $GITHUB_TOKEN
echo $FIGMA_ACCESS_TOKEN
```

---

## Figma Designs (Optional)

Duplicate the NovaTech designs to your own Figma account for the Figma MCP integration modules:

**[NovaTech Solutions — Figma File](https://www.figma.com/design/UZ2t3sc5vi2cn9MXHkOfLY/NovaTech-Solutions?node-id=1-2&p=f)**

Included designs:
- **Homepage** — current design
- **Homepage - Updated** — design changes used in demos

> This is optional. You can follow along with the videos without opening the file.

---

## Viewing Hidden Files

This project uses a `.claude/` folder that is hidden by default on most systems.

| OS      | Method                                              |
|---------|-----------------------------------------------------|
| macOS   | Finder: `Cmd + Shift + .`                           |
| Windows | File Explorer: View → Show → Hidden items           |
| Linux   | File manager: `Ctrl + H` or View → Show Hidden Files |
| VS Code | Hidden files are visible by default                 |
| Terminal | `ls -la`                                           |

---

## Pre-configured Branches

The repository includes branches for the Git Worktrees module:

- `feature/services-redesign` — Services page layout updates
- `feature/contact-form` — Form validation improvements
- `bugfix/responsive-nav` — Mobile navigation fixes

---

## Open Pull Requests

Two PRs are available for the MCP/GitHub integration demo:

- **PR #1**: Add client testimonials section
- **PR #2**: Update team page with new hires

---

## License

MIT — Educational project for Pluralsight.
