# linux-desktop

My Linux desktop configs.

## Install

1. Install the tools:

   ```bash
   sudo pacman -S git stow
   ```

2. Clone the repo wherever you want, then go into it:

   ```bash
   git clone https://github.com/maximebelotti/linux-desktop.git
   cd linux-desktop
   ```

3. Remove your existing configs (stow won't overwrite real files)

4. Link the configs into `~` and the assets into `~/.local/share` (run from inside the repo):

   ```bash
   stow -d .. -t ~ --no-folding linux-desktop
   stow -d . -t ~/.local/share --no-folding assets
   fc-cache -f
   ```

## Update

Run from inside the repo:

```bash
git pull
stow -d .. -t ~ --no-folding -R linux-desktop
stow -d . -t ~/.local/share --no-folding -R assets
fc-cache -f
```

## Uninstall

Run from inside the repo:

```bash
stow -d .. -t ~ -D linux-desktop
stow -d . -t ~/.local/share -D assets
cd ..
rm -rf linux-desktop
```
