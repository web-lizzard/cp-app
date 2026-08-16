FROM mcr.microsoft.com/devcontainers/base:ubuntu

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
	&& apt-get install -y --no-install-recommends zsh \
	&& rm -rf /var/lib/apt/lists/*

# Default login shell for the devcontainer user (Cursor integrated terminal picks this up too).
RUN chsh -s /usr/bin/zsh vscode

# Required so permissions.json can be bind-mounted at /home/vscode/.cursor/permissions.json.
RUN mkdir -p /home/vscode/.cursor && chown -R vscode:vscode /home/vscode/.cursor

# Required so host ~/.claude-personal can be bind-mounted for Claude Code credentials.
RUN mkdir -p /home/vscode/.claude-personal && chown -R vscode:vscode /home/vscode/.claude-personal
