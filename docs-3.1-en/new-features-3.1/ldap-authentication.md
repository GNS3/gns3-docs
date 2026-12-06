---
title: Directory Authentication (LDAP & Active Directory)
---

# Directory Authentication (LDAP & Active Directory)

GNS3 v3.1 introduces native enterprise directory federation, supporting **Microsoft Active Directory**, **OpenLDAP**, and **FreeIPA**. 

This feature centralizes identity management, eliminates manual account creation, and enforces Role-Based Access Control (RBAC) directly through directory security group memberships.

---

## Key Capabilities

* **Native Async Engine:** Powered by pure-Python `ldap3` delegated to non-blocking worker threads (`asyncio.to_thread`), preserving the FastAPI controller's async event loop.
* **Just-In-Time (JIT) Provisioning:** Users do not need to be pre-created in GNS3. When an engineer logs in with corporate or domain credentials, an internal account is provisioned automatically with `auth_source: ldap`.
* **Multi-Format Authentication:** Users can log in using their short username (`sAMAccountName` or `uid`), User Principal Name (`user@domain.com`), or official corporate email address.
* **Group Mapping:** Directory security groups map directly to internal GNS3 user groups (`Administrators`, `Users`, or custom groups), allowing the GNS3 ACL engine to enforce permissions dynamically.
* **Transport Security:** Full support for encrypted directory communication via **LDAPS (port 636)** and **StartTLS (port 389)**, with optional enterprise CA certificate validation.
* **Local Database Fallback:** Local accounts (such as `admin`) remain operational if the remote domain controller becomes temporarily unreachable.
* **Live Connection Diagnostic:** Built-in dry-run diagnostic test directly in the Web UI to verify network reachability, TLS trust, and bind credentials before saving.

---

## 🧭 Accessing Directory Management

Directory authentication is managed within the Controller Management interface:

1. Click the hamburger menu next to the **GNS3 Logo** at the top-left of the project canvas and select **Access Management**.
2. In the top navigation bar, select **Directory** (marked with the `lan` icon).

:::note Permissions
Access to the Directory Management panel requires the `Server.Audit` administrative privilege.
:::

---

### Header Controls & Live Diagnostics

* **Enable Directory Authentication:** Master slide toggle in the top-right header to activate or deactivate directory login without losing saved connection parameters.
* **Directory Connection Diagnostic Banner:** Click **Test Connection** at any time to run a non-destructive dry run against the directory controller. The server tests TCP reachability, TLS handshake negotiation, service account binding, and user search resolution.

---

### Card A: Connection & Credentials

Configures the directory endpoint, service account credentials, and transport security.

* **Use LDAPS (SSL/TLS) Switch:**  
  Toggles between encrypted LDAPS (defaults to port `636`) and standard LDAP (defaults to port `389`). Switching automatically updates the port field.
* **Server Host / IP:**  
  The hostname, Fully Qualified Domain Name (FQDN), IPv4, or IPv6 address of the directory controller (e.g., `dc1.example.com` or `192.0.2.10`).
* **Port:**  
  The directory port (between `1` and `65535`). Defaults to `636` for LDAPS or `389` for plain LDAP.
* **Service Account (Email, UPN, Username, or DN):**  
  The service account identity used by GNS3 to query the directory tree. Active Directory accepts User Principal Names (e.g., `svc-gns3@example.com`), Down-Level logon names (`DOMAIN\svc-gns3`), or full Distinguished Names (`CN=svc-gns3,OU=ServiceAccounts,DC=example,DC=com`).
* **Bind Password:**  
  The password for the service account. Click the visibility eye icon to toggle masking.
* **Security & Fallback Options:**
  * **Verify Certificate:** Validates the directory server's TLS certificate against trusted root authorities.
  * **Fallback to Local Database:** Allows local GNS3 accounts (such as `admin`) to authenticate if the directory server is offline or unreachable.
  * **Use StartTLS (for standard port 389):** Upgrades a plaintext connection on port `389` to TLS. Only visible when LDAPS is disabled.

---

### Card B: Directory Type & Search Scope

Configures directory schema presets and allowed login credential formats.

#### 1. Directory Type Presets
Select one of three pre-configured directory presets:
* **Active Directory:** Automatically configures Microsoft Active Directory attribute mappings (`sAMAccountName`, `userPrincipalName`, `mail`, `displayName`) and group query filters.
* **OpenLDAP / FreeIPA:** Configures POSIX and standard LDAP attributes (`uid`, `mail`, `cn`) and `groupOfNames` filters.
* **Custom:** Unlocks manual editing of search filters and attribute names.

#### 2. Search Scope & Username Formatting
* **Base DN:** The root subtree where user and group searches begin (e.g., `DC=example,DC=com` or `OU=Enterprise,DC=example,DC=com`).
* **Canonical Username Format:** The official attribute stored and displayed on the canvas and logs, regardless of which login credential format the user typed:
  * Active Directory: `sAMAccountName` (recommended), `userPrincipalName`, or `mail`.
  * OpenLDAP: `uid` (recommended), `mail`, or `cn`.

#### 3. Allowed Login Formats
Checkboxes allow users to authenticate using flexible identifiers:
* **Allow short username:** Supports short login IDs (e.g., `jdoe` via `sAMAccountName` or `uid`).
* **Allow User Principal Name (UPN):** Supports enterprise UPNs (e.g., `jdoe@example.com` via `userPrincipalName`). *(Active Directory only)*
* **Allow Email address:** Supports standard email addresses (e.g., `john.doe@example.com` via `mail`).

#### 4. Advanced Settings & Filters (Accordion)
Expanding the **Advanced Settings & Filters** panel exposes fine-grained parameters:
* **Network Timeout (seconds):** Network socket timeout for directory operations (configurable between `1` and `120` seconds; default: `10s`).
* **CA Certificate File (Optional):** Absolute host path to an enterprise private CA certificate bundle (e.g., `/etc/ssl/certs/enterprise-ca.pem`) for custom PKI environments.
* **Custom Filter Fields (Custom mode only):**
  * **User Search Filter:** Search template for finding users (e.g., `(&(objectClass=person)(|(uid={username})(sAMAccountName={username})))`).
  * **Username Attribute:** Attribute mapping to GNS3 username (default: `sAMAccountName` or `uid`).
  * **Email Attribute:** Attribute mapping to user email (default: `mail`).
  * **Full Name Attribute:** Attribute mapping to user display name (default: `displayName` or `cn`).
  * **Group Search Filter:** Search template for querying user group memberships (e.g., `(&(objectClass=group)(member={user_dn}))`).

---

### Card C: Group Mapping

The Group Mapping table bridges external directory security groups to internal GNS3 user groups for automated RBAC enforcement.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Default Fallback Group: [ Users ▼ ]                                         │
│ (Assigned to directory users who do not match any mapped security groups)   │
├────────────────────────────────────────────────┬────────────────────────────┤
│ Directory Security Group                       │ GNS3 Target Group          │
├────────────────────────────────────────────────┼────────────────────────────┤
│ Domain Admins                                  │ Administrators          🗑️ │
│ Domain Users                                   │ Users                   🗑️ │
│ Domain Guests                                  │ Guests                  🗑️ │
├────────────────────────────────────────────────┴────────────────────────────┤
│ [ + Add Group Mapping ]                                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

1. **Default Fallback Group:**  
   Dropdown selecting the internal GNS3 group assigned to authenticated users who do not match any explicit group mapping rule (defaults to `Users`).
2. **Directory Security Group Column:**  
   The name (Common Name, e.g. `Domain Admins`) or full Distinguished Name (`CN=Domain Admins,CN=Users,DC=example,DC=com`) of the directory security group.
3. **GNS3 Target Group Column:**  
   Dropdown populated with all active internal GNS3 groups. Selecting **Add Group...** from the dropdown opens the group creation modal directly from this screen.
4. **Add Group Mapping Button:**  
   Adds a new row to map additional directory groups.

:::info Dynamic Privilege Synchronization
Group memberships are evaluated dynamically upon each login. If an engineer is moved from `Domain Users` to `Domain Admins` in Active Directory, their permissions in GNS3 automatically upgrade on their subsequent login.
:::

---

## 📋 Standard Deployment Profiles

### Profile 1: Microsoft Active Directory (LDAPS Port 636)

```text
Connection & Credentials:
  Use LDAPS (SSL/TLS):            Enabled
  Server Host / IP:               dc1.example.com
  Port:                           636
  Service Account:                svc-gns3@example.com
  Bind Password:                  [Service Account Password]
  Verify Certificate:             Enabled
  Fallback to Local Database:     Enabled

Directory Type & Search Scope:
  Directory Type:                 Active Directory
  Base DN:                        DC=example,DC=com
  Canonical Username Format:      sAMAccountName
  Allowed Login Formats:          [x] Short username  [x] UPN  [x] Email

Group Mapping:
  Default Fallback Group:         Users
  Mappings:
    Domain Admins                 -> Administrators
    Domain Users                  -> Users
```

---

### Profile 2: OpenLDAP / FreeIPA (StartTLS Port 389)

```text
Connection & Credentials:
  Use LDAPS (SSL/TLS):            Disabled
  Server Host / IP:               ipa.example.org
  Port:                           389
  Service Account:                uid=svc-gns3,cn=users,cn=accounts,dc=example,dc=org
  Bind Password:                  [Service Account Password]
  Verify Certificate:             Enabled
  Use StartTLS:                   Enabled
  Fallback to Local Database:     Enabled

Directory Type & Search Scope:
  Directory Type:                 OpenLDAP / FreeIPA
  Base DN:                        dc=example,dc=org
  Canonical Username Format:      uid
  Allowed Login Formats:          [x] Short username  [x] Email

Group Mapping:
  Default Fallback Group:         Users
  Mappings:
    admins                        -> Administrators
    ipausers                      -> Users
```

---

## 🔄 User Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer / User
    participant WebUI as GNS3 Web UI
    participant Controller as GNS3 Controller
    participant LDAP as Directory Controller (AD/LDAP)

    User->>WebUI: Enters username (jdoe, jdoe@example.com) & password
    WebUI->>Controller: POST /v3/access/users/authenticate
    alt Directory Authentication Enabled
        Controller->>LDAP: Binds with Service Account
        Controller->>LDAP: Searches Base DN using generated user filter
        LDAP-->>Controller: Returns User DN & canonical attributes
        Controller->>LDAP: Re-binds using User DN & submitted password
        alt User Authentication Successful
            LDAP-->>Controller: Bind OK
            Controller->>LDAP: Queries user security group memberships
            LDAP-->>Controller: Returns group memberships
            Controller->>Controller: JIT provisions or refreshes user profile
            Controller->>Controller: Maps directory groups to GNS3 target groups
            Controller-->>WebUI: Issues signed JWT Access Token
            WebUI-->>User: Redirects to Lab Dashboard
        else Invalid Credentials
            LDAP-->>Controller: Invalid Credentials
            alt Fallback to Local Enabled
                Controller->>Controller: Checks local database for user
            else Fallback Disabled
                Controller-->>WebUI: 401 Unauthorized
            end
        end
    else Directory Authentication Disabled
        Controller->>Controller: Authenticates against local database
    end
```
