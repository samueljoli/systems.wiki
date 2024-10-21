When changing hostname, simply running:
```bash
rebuild system
```
will result in something similar:
```bash
building the system configuration...
error: flake 'git+file:///Users/sjoli/development/systems' does not provide attribute 'packages.aarch64-darwin.darwinConfigurations.CURRENT_HOSTNAME', 'legacyPackages.aarch64-darwin.darwinConfigurations.CURRENT_HOSTNAME.system' or 'darwinConfigurations.CURRENT_HOSTNAME.system'
```
reasoning being, nix expects the current hostname and not the one you're attempting to update. To remedy, simply rebuild using the following method:
```bash
```