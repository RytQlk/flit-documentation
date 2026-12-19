# Signing in and managing authentication

Flit supports local accounts and optional Microsoft Entra ID sign-in. An
administrator controls which users can access Flit and whether they have the
`admin` or `user` role.

## Local sign-in

The first installation creates the bootstrap administrator configured during
setup. Sign in with that account and replace its temporary password when
prompted.

Administrators can create additional local users from **Access → Users**. A
new or reset temporary password is shown once and must be delivered through a
secure channel. The user must change it at the next sign-in.

Passwords must meet the installation's configured minimum length. The beta.6
default is 12 characters; it does not impose separate number or symbol rules.
Flit stores local passwords as Argon2id hashes and never displays an existing
password.

Repeated failed sign-in attempts can lock an account temporarily. An
administrator can review the account status and reactivate a locked or disabled
user from **Access → Users**.

## Microsoft Entra ID

Entra sign-in requires the SSO Compose overlay and Microsoft application
settings. Follow [Microsoft SSO login setup](MICROSOFT_SSO_SETUP.md) for the
complete configuration.

Administrators can add an email address to a Team before that person first
signs in. Flit keeps the membership pending and activates it after the matching
Entra identity signs in. This is an email-based assignment; beta.6 does not
document automatic Entra group synchronization.

## Roles

| Role | Access |
| --- | --- |
| `admin` | Admin console, configuration, governance, analytics, and Chat |
| `user` | Chat and resources granted through the user's Teams or keys |

Role and account-status changes are administrator actions. Disabling a user
blocks new access; review that user's keys and Team memberships separately when
offboarding them.

## Sessions and account settings

Browser sessions use an HTTP-only cookie and CSRF protection for state-changing
requests. `SESSION_TTL_SECONDS` controls the local-session lifetime; the
release default is one hour. Signing out invalidates the current server-side
session.

A signed-in local user can change their password from **Account settings**.
Entra-only users manage their corporate credential with Microsoft rather than
through Flit.
