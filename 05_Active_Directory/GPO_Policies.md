# Group Policy Configuration — SkyHorizon Airlines

## 1. Overview

Group Policy Objects (GPOs) were configured to enforce security settings and improve the security of the SkyHorizon Airlines domain environment.

Three GPOs were created as part of the Active Directory implementation.

## 2. GPO_Screen_Lock_Policy

**Purpose:** Protect employee computers from unauthorized access when users leave their workstations unattended.

**Linked OU:** `SkyHorizon_Organization`

### Configured Settings

The following settings were configured:

| Policy Setting | Configuration |
|---|---|
| Enable screen saver | Enabled |
| Password protect the screen saver | Enabled |
| Screen saver timeout | 600 seconds (10 minutes) |

### Security Benefit

This policy helps prevent unauthorized access to unattended workstations by requiring password authentication after the screen saver is activated.

## 3. GPO_Account_Lockout_Policy

**Purpose:** Protect domain accounts against repeated incorrect password attempts.

**Linked Location:** Domain root (`skyhorizon.local`)

### Configured Settings

| Policy Setting | Configuration |
|---|---|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

### Security Benefit

This policy helps reduce the risk of password-guessing attacks by temporarily locking accounts after repeated failed login attempts.

## 4. GPO_Windows_Firewall_Policy

**Purpose:** Enforce Windows Defender Firewall settings on managed computers.

**Linked OU:** `SkyHorizon_Organization`

### Configured Settings

| Firewall Profile | Firewall State |
|---|---|
| Domain Profile | On |
| Private Profile | On |
| Public Profile | On |

Additional firewall settings:

- Inbound connections: Block by default.
- Outbound connections: Allow by default.

### Security Benefit

The firewall policy helps protect computers against unauthorized incoming network connections.

## 5. Policy Management

The GPOs were created and configured using the Group Policy Management Console (GPMC).

The `gpupdate /force` command was used to request an update of Group Policy settings.

The `gpresult /r` command was used to inspect the applied Group Policy Objects on the server.

## 6. Verification Status

The account lockout policy appeared in the applied Group Policy Objects reported on the server.

The screen lock and firewall policies were configured, but their effective application has not yet been fully verified on a domain-joined Windows client.

A suitable Windows client joined to the domain is required to complete client-side testing.

## 7. Security Benefits Summary

- Improved workstation security.
- Reduced risk from repeated password attempts.
- Centralized firewall configuration.
- Consistent security policy management.
- Better protection for domain resources.
