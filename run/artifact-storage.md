# Artifact storage

Choose where your members' artifacts sync between their devices, in Swarmix's storage, your own S3-compatible bucket, or nowhere.

Who can do this: **Org admin**

Read this page at [docs.swarmix.ai/en/run/artifact-storage](https://docs.swarmix.ai/en/run/artifact-storage).

Each member's [artifacts](../work/project-information/artifacts.md) sync between their own devices. Hive encrypts each file on the device with the member's own key before it leaves. **Artifact Storage** chooses where those encrypted copies live for your whole organization.

> [!NOTE]
> **Before you start**
> You need the organization admin role. For your own bucket, have the bucket's address, name and access keys ready.

## Choose where artifacts sync

1. In the Swarmix web dashboard, open **Artifact Storage**.
2. Under **Storage**, choose one:
   - **Swarmix storage**: artifacts sync through Swarmix's storage in the EU. The default.
   - **Your own bucket**: artifacts sync to an S3-compatible bucket of your organization.
   - **Local only**: artifacts stay on each device and don't sync.
3. Click **Save**. For **Your own bucket**, fill in the bucket first (below).

Swarmix Core tells each member's Hive about the change. Each person reaches only their own folder in the storage.

> [!WARNING]
> Changing where artifacts sync moves no files. Files already stored stay where they are until someone moves them by hand.

## Use your own bucket

1. Choose **Your own bucket**. The **Your bucket** section opens.
2. Choose the **Provider**: **Cloudflare R2**, **S3 with STS (AWS, MinIO, Wasabi)** or **S3 without STS (signed links per file)**.
3. Enter the bucket's details:
   - For Cloudflare R2: **Cloudflare account id**, **Bucket**, **Access key id**, **Secret access key** and, for short-lived credentials, a **Cloudflare API token** with R2 rights. For an EU bucket, enter its **S3 endpoint** too.
   - For S3: **S3 endpoint**, **Bucket**, **Region**, **Access key id** and **Secret access key**. With STS, add the **Role ARN** and, if it differs from the S3 endpoint, the **STS endpoint**.
4. Set **Device access lasts**: how many minutes, from 15 to 60, a device's access to the bucket lasts before Swarmix Core renews it.
5. Click **Save**.

Swarmix Core writes a test file in the bucket before it saves the settings. If the test fails, the page shows the bucket's answer under the form. The bucket must answer at a public https address.

Swarmix Core keeps the secrets you save. The form shows that it holds a secret and keeps it until you enter a new one.

## Read the storage used

The line at the bottom of the page shows how much your members store and in how many files, with the date Swarmix last measured it.

## Best practices

- **Choose the storage before members start working.** A later change moves no stored files.

## FAQ

**"Storage is not set up on this server, so artifacts stay on each device for now."**

Swarmix storage isn't available on your server yet. Artifacts stay on each device. Choose **Your own bucket**, or contact Swarmix.

**"The bucket cannot be reached right now, so artifacts stay on each device until it can."**

Swarmix Core can't reach your bucket. Check the bucket and its keys. Sync starts again once the bucket answers.

**Can Swarmix read the files in our bucket?**

Hive encrypts each file on the member's device with the member's own key. The bucket holds encrypted copies. See [Encryption and keys](../security/encryption-and-keys.md).

**Why can't I see Artifact Storage?**

The page is for organization admins. Ask an admin of your organization.

## Related

- [Encryption and keys](../security/encryption-and-keys.md)
- [The web dashboard](./web-dashboard.md)
