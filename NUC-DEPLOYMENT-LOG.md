# NUC Deployment Log — all-dev-hermesagent

This document records the exact sequence of commands used to install and configure the **all-dev-hermesagent** snap on the target NUC (Basil-nuc).

## 1. Installation
The snap was installed from the local build artifact:
```bash
sudo snap install --dangerous all-dev-hermesagent_0.12.0_amd64.snap
```

## 2. Interface Connections
Required security interfaces were connected manually to grant necessary system permissions:
```bash
sudo snap connect all-dev-hermesagent:removable-media :removable-media
sudo snap connect all-dev-hermesagent:ssh-keys :ssh-keys
```



## 3. Service Initialization
All internal services were enabled to ensure they start automatically on system boot:
```bash
sudo snap set all-dev-hermesagent acp-service=enabled
sudo snap set all-dev-hermesagent agent-service=enabled
sudo snap set all-dev-hermesagent gateway-service=enabled
sudo snap set all-dev-hermesagent dashboard-service=enabled
```

## 4. Control Tower (CT) Integration — REMOVED
This step applied to 0.12.0 only. The CT engine plugin is deprecated, and all
CT integration was stripped from the snap in **0.16.0**: the `ct-engine` app,
the content plugs, the `ct-client` hooks and the `ct-*` config keys are gone.
The `snap set ct-*` commands this step used to list are gone; setting those
keys now has no effect.

## 5. Final Verification
The services were restarted to apply all configuration changes:
```bash
sudo snap restart all-dev-hermesagent
```

### Verification Commands
The following commands were used to verify the operational state:
```bash
# Check service status
snap services all-dev-hermesagent

# Verify configuration keys
snap get all-dev-hermesagent

# Verify interface connections
snap connections all-dev-hermesagent
```

---
**Status**: DEPLOYED & VERIFIED (0.12.0)
**Environment**: Basil-nuc (Ubuntu Core / amd64)

> Since 0.16.0 the interface list has changed: `browser-support` and `opengl`
> are needed for the browser tools, and there are no CT content interfaces.
> Verify a deployment with `sudo all-dev-hermesagent.sim-doctor`.
