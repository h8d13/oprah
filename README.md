# oprah

A pacman hook that lists orphaned packages after each transaction.

Removing orphans inside a hook can't work (pacman holds the db lock during
the transaction), and auto-removing them unattended is destructive — so this
only **reports** them and prints the command to remove them yourself:

    sudo pacman -Rns $(pacman -Qtdq)

## Files
- `check-orphans` — installed to `/usr/share/libalpm/scripts/check-orphans`
- `check-orphans.hook` — installed to `/usr/share/libalpm/hooks/check-orphans.hook`
