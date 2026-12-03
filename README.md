Install mise, then let the repository bootstrap the machine:

```sh
curl https://mise.run | sh
export PATH="$HOME/.local/bin:$PATH"
mise bootstrap --from https://github.com/ethansaxenian/dotfiles.git --from-dir "$HOME/.dotfiles"
```

To work from a local checkout instead:

```sh
git clone https://github.com/ethansaxenian/dotfiles.git $HOME/.dotfiles
mise -C $HOME/.dotfiles bootstrap
```
