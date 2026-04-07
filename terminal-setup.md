# Terminal Setup

## Prerequisites
- macOS with Homebrew installed
- Zsh (default on macOS)

---

## 1. Install Zinit (Zsh Plugin Manager)
```bash
bash -c "$(curl --fail --show-error --silent --location https://raw.githubusercontent.com/zdharma-continuum/zinit/HEAD/scripts/install.sh)"
```

## 2. Install Starship Prompt
```bash
brew install starship
```

## 3. Install Nerd Font (for Starship icons)
```bash
brew install --cask font-jetbrains-mono-nerd-font
```

## 4. Add Plugins to ~/.zshrc
Add the following to your `~/.zshrc`:
```zsh
# Zinit plugins
zinit light zsh-users/zsh-autosuggestions
zinit light zsh-users/zsh-syntax-highlighting
zinit light zsh-users/zsh-completions
zinit light Aloxaf/fzf-tab

# Starship prompt (must be last)
eval "$(starship init zsh)"
```

## 5. Install fzf (required for fzf-tab)
```bash
brew install fzf
```

## 6. Apply Changes
```bash
source ~/.zshrc
```

## 7. Set Font in Terminal
In iTerm2: Preferences → Profiles → Text → Font → select `JetBrainsMono Nerd Font`
