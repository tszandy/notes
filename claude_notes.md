
sudo npm install -g @anthropic-ai/claude-code

## add the following to .zshrc or .bashrc
```
export ANTHROPIC_BASE_URL=http://localhost:1234
export ANTHROPIC_API_KEY=lmstudio
alias claude="claude --model google/gemma-4-e4b"
```

## Table of Contents
- [Help](#help)
- [Coding](#coding)
- [Conversation analysis](#conversation-analysis)
- [Conversation management](#conversation-management)
- [Model management](#model-management)
- [Tools](#tools)
- [Configuration](#configuration)
- [Keep Context Clean](#keep-context-clean)
- [Install Playwright MCP Server](#install-playwright-mcp-server)
 
### Help
#### Show help and available commands
    /help
 
### Coding
#### Orchestrate large-scale changes across a codebase in parallel (skill)
    /batch
#### Copy the last assistant response to clipboard
    /copy
#### Initialize project with a CLAUDE.md guide
    /init
#### Enter plan mode directly from the prompt
    /plan
#### Opens your project's persistent memory file for editing
    /memory
#### Complete a security review of the pending changes on the current branch
    /security-review
#### Review changed files for code reuse, quality, and efficiency issues, then fix them (skill)
    /simplify
 
### Conversation analysis
#### Free up context by summarizing the conversation so far
    /compact
#### Visualize current context usage as a colored grid
    /context
#### Export the current conversation as plain text
    /export
#### Generate a report analyzing your Claude Code sessions, including project areas, interaction patterns, and friction points
    /insights
#### Generate a one-line summary of the current session on demand
    /recap
#### Show session cost, plan usage limits, and activity stats
    /usage (/cost, /stats)
 
### Conversation management
#### Ask a quick side question without adding to the conversation
    /btw
#### Start a new conversation with empty context
    /clear (/new, /reset)
#### Resume a conversation by ID or name, or open the session picker
    /resume (/continue)
    #### Rewind the conversation and/or code to a previous point, or summarize from a selected message
    /rewind (/checkpoint, /undo)
 
### Model management
#### Set the model effort level
    /effort
#### Select or change the AI model
    /model
 
### Tools
#### Connect to an IDE for integrated development features
    /ide
#### Manage agent configurations
    /agents
#### Manage MCP server connections and OAuth authentication
    /mcp
#### Manage allow, ask, and deny rules for tool permissions
    /permissions (/allowed-tools)
#### Create, update, list, or run routines
    /schedule (/routines)
#### List available skills
    /skills
#### List and manage background tasks
    /tasks (/bashes)
 
### Configuration
#### Open the Settings interface to adjust theme, model, output style, and other preferences
    /config (/settings)
#### Diagnose and verify your Claude Code installation and settings
    /doctor
#### Open or create your keybindings configuration file
    /keybindings
#### Configure Claude Code's status line
    /statusline show model name and context percentage with a progress bar
#### Configure terminal keybindings for Shift+Enter and other shortcuts
    /terminal-setup
#### Change the color theme
    /theme
 
### Keep Context Clean
#### Exits the chat session completely
    /exit
#### Clears the entire session context and chat history
    /clear
#### Compacts the chat & context into a small summary
    /compact
#### Rewind to a previous point in the session
Press ESC twice
#### Rename the current conversation 
    /rename $newname
 
#### Install Playwright MCP Server
    claude mcp add playwright --scope user -- npx @playwright/mcp@0.0.70 --isolated