# Managing Nix Store Size with Direnv

## The Problem

When using `nix-direnv`, each project creates GC roots in `.direnv/` to prevent development environments from being garbage collected. This is intentional - it keeps environments cached for instant shell activation. However, these roots accumulate and prevent `nix-store --gc` from reclaiming space.

**Current situation**: 39GB store with 178/263 GC roots from direnv across 30+ projects.

## Understanding the Tradeoff

- **Keep .direnv**: Instant shell activation, no rebuilds
- **Remove .direnv**: Save disk space, but next activation rebuilds the environment

## Recommended Workflow

### 1. Regular Cleanup (Monthly)

Run this monthly to identify stale environments:

```bash
# Find projects not touched in 60+ days
find ~/development -name ".direnv" -type d -mtime +60 -exec dirname {} \;

# Review the list, then clean if appropriate
find ~/development -name ".direnv" -type d -mtime +60 -exec rm -rf {} +

# Garbage collect
nix-store --gc
```

### 2. Project-Specific Cleanup

When you're done with a project or switching focus:

```bash
# Clean a specific project
rm -rf ~/development/old-project/.direnv
direnv reload  # This will rebuild on next cd if needed
```

### 3. Archive Inactive Projects

For projects you're archiving but might return to:

```bash
# Move to archive location
mkdir -p ~/archive
mv ~/development/old-project ~/archive/

# Clean all archived projects
find ~/archive -name ".direnv" -type d -exec rm -rf {} +
```

### 4. Smart Cleanup Script

Create a helper script to identify cleanup candidates:

```bash
#!/usr/bin/env bash
# Save as: ~/bin/nix-direnv-cleanup

echo "=== Direnv environments by last access time ==="
find ~/development -name ".direnv" -type d -print0 | \
  xargs -0 stat -f "%m %N" 2>/dev/null | \
  sort -n | \
  awk '{
    age = (systime() - $1) / 86400
    if (age > 30) {
      printf "%.0f days: %s\n", age, $2
    }
  }'

echo ""
echo "=== Current store size ==="
du -sh /nix/store

echo ""
echo "=== Direnv GC root count ==="
nix-store --gc --print-roots | grep -c "\.direnv"

echo ""
echo "To clean environments older than 60 days:"
echo "  find ~/development -name '.direnv' -type d -mtime +60 -exec rm -rf {} +"
```

### 5. Pre-Cleanup Checklist

Before removing `.direnv` directories:

- [ ] Ensure you're not actively working in those projects
- [ ] Check if any shells are currently using those environments (`ps aux | grep direnv`)
- [ ] Consider if rebuilding will be costly (large Rust/C++ projects with many deps)

## Configuration Options

### Option 1: Disable GC Root Creation (Not Recommended)

You can disable GC roots entirely in `~/.config/nix-direnv/direnvrc`:

```bash
# This will rebuild every time - only for tiny projects
: ${NIX_DIRENV_NO_PERSIST:=0}
```

### Option 2: Keep Fewer Profile Generations

Limit home-manager generations:

```bash
# Clean old generations
nix profile wipe-history --older-than 30d

# Or manually
nix-env --delete-generations +5  # Keep last 5 generations
home-manager expire-generations "-30 days"
```

## Best Practices

### Do This:

1. **Use shared nixpkgs input**: Share `nixpkgs` input across projects to maximize deduplication
2. **Clean when switching contexts**: Leaving a project for weeks? Clean its `.direnv`
3. **Monitor store size**: Run `du -sh /nix/store` periodically
4. **Archive inactive projects**: Move to a separate directory and clean their environments

### Don't Do This:

1. **Don't clean active projects**: You'll rebuild unnecessarily
2. **Don't use `--delete-older-than 1d`**: Too aggressive, you'll constantly rebuild
3. **Don't ignore the problem**: Set a calendar reminder to review monthly

## Automation Ideas

### Cron Job (Optional)

Add to crontab to clean monthly:

```bash
# Run on 1st of month at 2am
0 2 1 * * find ~/development -name ".direnv" -type d -mtime +90 -exec rm -rf {} + && nix-store --gc
```

### Git Hook (Optional)

Add to `~/.config/git/hooks/post-checkout`:

```bash
#!/usr/bin/env bash
# When switching projects, offer to clean old environment
if [ -d ".direnv" ]; then
  last_access=$(stat -f "%Sa" -t "%Y-%m-%d" .direnv)
  echo "Last direnv access: $last_access"
  echo "Run 'rm -rf .direnv' to clean if switching away from this project"
fi
```

## Quick Reference

```bash
# Check current state
du -sh /nix/store
nix-store --gc --print-roots | grep -c "\.direnv"

# Clean environments older than 60 days
find ~/development -name ".direnv" -type d -mtime +60 -exec rm -rf {} +

# Clean specific project
rm -rf path/to/project/.direnv

# Garbage collect
nix-store --gc

# Check what's taking space (requires jq)
nix path-info --all --json | jq -r '.[] | "\(.narSize)\t\(.path)"' | sort -n | tail -20
```

## When to Break the Rules

**Keep .direnv even if old** for:
- Large C++ projects (LLVM, Chromium, etc.) - rebuilds are expensive
- Projects with specific toolchain versions that are hard to reproduce
- Active client work where you context-switch frequently

**Aggressively clean** for:
- Simple Node/Python projects - rebuild is fast
- Tutorial/learning repos - you can always recreate
- Experimental projects - if you haven't touched it in 90 days, you probably won't

## Monitoring Your Success

Track these metrics monthly:

```bash
# Store size trend
du -sh /nix/store > ~/nix-store-size.log

# GC root count
nix-store --gc --print-roots | wc -l >> ~/nix-gc-roots.log
```

Goal: Keep store under 50GB, GC roots under 200.

## Reference:
- https://nixos.wiki/wiki/Cleaning_the_nix_store
