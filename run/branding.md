# Branding and themes

Put your company's logo, tagline and header image in Studio and on your sign-in page, and publish colour themes for your members.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/branding](https://docs.swarmix.ai/en/run/branding).

Your members see your company's logo in Studio's title bar and on the home page. You can add a tagline and a header image, and publish themes in your company's colours.

> [!NOTE]
> **Before you start**
> You need the organization admin role and the Swarmix Studio desktop app. Both sections sit under **Settings → Organization**. **Custom Themes** shows only when Swarmix has turned custom themes on for your organization.

## Add your logo and header image

1. Open **Settings → Organization → Branding**.
2. Next to **Logo**, click **Upload** and choose an image made for light backgrounds.
3. Next to **Logo for dark backgrounds**, upload a version for dark themes, such as a white logo.
4. Next to **Header image**, upload a banner for the top of the home page.
5. Check the image in the dialog and click **Upload**.

Images can be PNG, JPEG, WebP or SVG. For a logo, Studio trims empty borders and scales a large image down. For the header image, Studio keeps the whole image, and the home page decides its height and the part in view. An SVG uploads as it is, so embed its fonts and images or turn them into paths.

| Image | Largest file | Smallest size | Recommended |
|---|---|---|---|
| Logo, Logo for dark backgrounds | 1 MB | 128 px on the short side | 256 px on the short side |
| Header image | 5 MB | 1200 px wide | 2400 × 800 px |

Without a logo, Studio shows your organization's initials. Without a dark logo, dark themes show the logo.

## Add a tagline

Type up to 140 characters in **Tagline** and click **Save**. It shows with the logo at the top of the home page. Without a tagline, Studio shows its own line under the greeting.

Your logo, tagline and header image are public: your organization's sign-in page shows them too.

## Create a theme

1. Open **Settings → Organization → Custom Themes** and click **New**.
2. Enter a **Name**, such as "Acme Winter", choose what it **Starts from**, and click **Create**.
3. In the editor, change the colours you need. Colours you don't change keep the starting theme's.
4. Click **Save draft**.

Only organization admins see a draft. To try it, choose it in your own **Appearance** settings.

To start from a file, click **Upload** in the list. Under **Theme file**, **Download** saves a theme to keep it or use it in another organization.

## Publish a theme

1. Open the theme and click **Publish**.
2. Confirm.

Members see the theme in **Appearance**, and members already using it see the change at once. Later edits stay in the draft until you publish again. **Unpublish** hides the theme from members and keeps the draft. See [Appearance](../work/settings/appearance.md).

## Show a theme for a season

Under **Shown**, set **From** and **Until**. Members see the theme from the first day to the last, by their own computer's clock. Outside those days, members using it go back to their own choice. The dates go live when you publish.

## Set a theme with a policy

In a policy, open **General › Appearance** and choose your theme under **Theme**. Lock it to stop members from changing it. See [How policies work](./policies/how-policies-work.md).

## Best practices

- **Upload both logos.** A dark logo on a dark theme can disappear.
- **Try a draft in Appearance** before you publish it.
- **Use dates for event themes** instead of publishing and unpublishing by hand.

## FAQ

**I can't delete a theme.**

A policy sets it. Studio lists the policies under "Theme in use". Choose another theme in those policies, then delete it.

**I don't see Custom Themes.**

Swarmix turns custom themes on for each organization. Ask Swarmix to turn them on for yours.

## Related

- [Appearance](../work/settings/appearance.md)
- [How policies work](./policies/how-policies-work.md)
