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

4. Link the configs into `~` (run from inside the repo):

   ```bash
   stow -d .. -t ~ --no-folding linux-desktop
   ```

## Update

Run from inside the repo:

```bash
git pull
stow -d .. -t ~ --no-folding -R linux-desktop
```

## Uninstall

Run from inside the repo:

```bash
stow -d .. -t ~ -D linux-desktop
cd ..
rm -rf linux-desktop
```
