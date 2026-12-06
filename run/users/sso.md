# Single sign-on

Let your members sign in with your company's identity provider, join your organization by email domain, and stop password sign-in.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/users/sso](https://docs.swarmix.ai/en/run/users/sso).

With single sign-on, your members sign in to Swarmix with your company's identity provider instead of a Swarmix password. Studio, Web Studio and the add-ins use the same Swarmix sign-in.

## How members sign in

The Swarmix sign-in page offers email and password, and a button for each shared sign-in provider Swarmix has set up, such as Google, Microsoft or GitHub. Swarmix Core also supports any OpenID Connect provider, such as Okta, Auth0 or Keycloak.

Your organization can have its own provider, such as your company's Okta or Microsoft Entra ID app. For your organization's members, it replaces Swarmix's shared providers.

## Let people join by email domain

A verified domain is an email domain your organization has proved it owns, with a DNS TXT record. With a verified domain and your organization's own provider:

- A person who signs in with your organization's provider and has an email address in that domain joins your organization as a member. This also applies to people who already have an account, at their next sign-in with your provider.
- Your identity provider can link existing Swarmix accounts in that domain through [SCIM provisioning](./scim.md).

A person with an invitation joins through the invitation instead, with the role it names. Sign-ins with Swarmix's shared providers, such as Google, don't add anyone to your organization.

## Stop password sign-in

With Enforce SSO on, your members can't sign in with a password. A member who tries sees: "Your organization "&lt;name&gt;" requires SSO login. Use the SSO option instead."

## Set up single sign-on for your organization

The web dashboard and Studio have no screens for these settings yet. Swarmix sets them up on request:

- your organization's own sign-in provider;
- verified domains, with the DNS TXT record you add at your domain's DNS host;
- Enforce SSO.

Contact Swarmix with your organization's name, the domains and the provider's details.

```mermaid
flowchart LR
P[Person at company.com] -- "Sign in with your company's provider" --> I[Company identity provider]
I -- "verified person" --> C[Swarmix Core]
C -- "company.com is verified" --> O[Member of your organization]
```

*Signing in with your company's provider and joining the organization by domain.*

## Best practices

- **Verify your domain before you connect SCIM.** SCIM then links people who already have a Swarmix account.
- **Turn on Enforce SSO once your provider works for each member.** From then on, members can't sign in with a password, admins included.

## FAQ

**Can someone take over an account with single sign-on?**

Your organization's provider can sign in to an existing account only for an email in your verified domain, or when the account has no password and belongs to your organization only. Swarmix's shared providers can't sign in to an account they weren't linked to.

**A member signed in with single sign-on but didn't join the organization. Why?**

They signed in with one of Swarmix's shared providers instead of your organization's provider, or their email domain is not verified for your organization. Invite them from [Members](./members.md), or ask Swarmix to verify the domain.
