# gdscript-lsp

GDScript Language Server plugin for Claude Code. Provides code intelligence for Godot 4.x `.gd` files.

## Features

- Code completion
- Go to definition
- Find references
- Hover information
- Diagnostics

## Prerequisites

### 1. Godot Editor

Godot 4.x must be installed and running with the Language Server enabled.

**Enable LSP in Godot:**
1. Open Godot Editor
2. Go to `Editor > Editor Settings`
3. Search for "Language Server"
4. Enable `Language Server > Use Language Server`
5. Set `Language Server > Remote Host` to `127.0.0.1`
6. Set `Language Server > Remote Port` to `6005`

### 2. socat

Install socat to bridge the TCP connection:

**macOS:**
```bash
brew install socat
```

**Ubuntu/Debian:**
```bash
sudo apt install socat
```

**Arch Linux:**
```bash
sudo pacman -S socat
```

## Installation

### 1. Add the marketplace

```bash
claude plugin marketplace add iwasaki1112 --source github:iwasaki1112/gdscript-lsp
```

### 2. Install the plugin

```bash
claude plugin install gdscript-lsp@iwasaki1112
```

## Usage

1. Start Godot Editor with your project open (LSP server starts automatically)
2. Run Claude Code in your Godot project directory
3. Edit `.gd` files with full LSP support

## Troubleshooting

### Check if Godot LSP is running

```bash
lsof -i :6005
```

You should see Godot listening on port 6005.

### Test the connection

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | socat - TCP:localhost:6005
```

### Common Issues

- **No response from LSP**: Make sure Godot Editor is running with your project open
- **Connection refused**: Check that the Language Server is enabled in Godot settings
- **socat not found**: Install socat using your package manager

## License

MIT

## Author

[iwasaki1112](https://github.com/iwasaki1112)
