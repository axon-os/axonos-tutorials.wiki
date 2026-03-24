# Create a Permanent Facebook Token for Page Posting

This guide explains how to generate a **permanent System User token** via Meta Business Manager for server-to-server integrations (e.g., automated posting to a Facebook Page). Unlike standard User tokens — which are tied to a personal profile and can be invalidated by password changes or session expiry — a System User token is designed to remain valid permanently as long as the app retains its permissions.

---

## Prerequisites

Before you begin, ensure you have:

- A **Meta Business Account** (Business Portfolio) at [business.facebook.com](https://business.facebook.com)
- A **Facebook App** of type **Business** associated with that Business Portfolio
- **Admin access** to the Business Portfolio
- The target **Facebook Page** added to the Business Portfolio

---

## Step 1: Create a Business App

If you do not already have a Business-type app, create one:

1. Go to [developers.facebook.com](https://developers.facebook.com) and click **My Apps > Create App**.
2. When prompted for an app type, select **Business**.
3. Fill in the app name, contact email, and select your **Business Portfolio** from the dropdown.
4. Click **Create App**.

> **Important:** The app must be linked to your Business Portfolio — not created as a personal app — otherwise System User tokens will not be available.

---

## Step 2: Create a System User

1. Go to **Business Settings** at [business.facebook.com/settings](https://business.facebook.com/settings).
2. In the left sidebar, navigate to **Users > System Users**.
3. Click **Add**.
4. Enter a descriptive name (e.g., `AutoPoster`) and select the role **Admin**.
5. Click **Create System User**.

---

## Step 3: Assign Assets to the System User

The System User must be granted access to both the Facebook Page and the Business App before a token can be generated.

### Assign the Facebook Page

1. On the System Users page, select your newly created System User.
2. Click **Add Assets**.
3. Under the **Pages** category, locate and select your target Facebook Page.
4. Set the permission level to **Full Control** (or at minimum **Create Content** if you only need to post).
5. Click **Save Changes**.

### Assign the App

1. Still in **Add Assets**, switch to the **Apps** category.
2. Select your Business App.
3. Set the permission level to **Full Control**.
4. Click **Save Changes**.

---

## Step 4: Generate the Token

1. Return to **Business Settings > Users > System Users** and select your System User.
2. Click **Generate New Token**.
3. In the dialog:
   - Select your **Business App** from the app dropdown.
   - Enable the following permissions:
     | Permission | Purpose |
     |---|---|
     | `pages_manage_posts` | Create, edit, and delete posts on the Page |
     | `pages_show_list` | List Pages the user/system user manages |
     | `pages_read_engagement` | Read page likes, comments, and shares |
   - Set the **token expiration** to **Never** (System User tokens for Business apps default to non-expiring).
4. Click **Generate Token** and complete any additional authorization prompts.

---

## Step 5: Save the Token

> **The token is shown only once.** Copy it immediately and store it securely.

Recommended storage locations:

- A `.env` file in your project (never commit to source control):
  ```env
  FACEBOOK_SYSTEM_USER_TOKEN=your_token_here
  FACEBOOK_PAGE_ID=your_page_id_here
  ```
- A secrets manager such as **HashiCorp Vault**, **AWS Secrets Manager**, or **Azure Key Vault**.

---

## Step 6: Retrieve the Page Access Token

A System User token is a **User-level token** scoped to the System User. To post to a specific Page, you must exchange it for a **Page Access Token**:

```bash
curl -X GET "https://graph.facebook.com/v21.0/me/accounts" \
  -H "Authorization: Bearer $FACEBOOK_SYSTEM_USER_TOKEN"
```

The response will list all Pages the System User has access to, along with their individual `access_token` values:

```json
{
  "data": [
    {
      "access_token": "<PAGE_ACCESS_TOKEN>",
      "category": "Software",
      "name": "My Company Page",
      "id": "123456789",
      "tasks": ["CREATE_CONTENT", "MANAGE"]
    }
  ]
}
```

Store or cache the `access_token` for the target page — this is the token you use for posting.

> **Note:** Page Access Tokens obtained from a System User token inherit the non-expiring property of the System User token. They do not need to be refreshed.

---

## Step 7: Post to the Page

Use the Page Access Token to publish content:

```bash
curl -X POST "https://graph.facebook.com/v21.0/$FACEBOOK_PAGE_ID/feed" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello from the API!",
    "access_token": "<PAGE_ACCESS_TOKEN>"
  }'
```

A successful response returns the new post ID:

```json
{
  "id": "123456789_987654321"
}
```

---

## Token Lifecycle and Maintenance

| Scenario | Impact |
|---|---|
| App password change | No impact — System User tokens are app-scoped, not account-scoped |
| Personal profile deactivated | No impact — System User is independent of any personal account |
| App removed from Business Portfolio | Token becomes invalid |
| Page removed from Business Portfolio | Token loses Page permissions |
| App permissions revoked | Token loses those specific permissions |

To verify a token is still valid at any time:

```bash
curl "https://graph.facebook.com/debug_token?input_token=<TOKEN>&access_token=<APP_ID>|<APP_SECRET>"
```

---

## Troubleshooting

**"An unknown error has occurred" when generating the token**
- Ensure the app is of type **Business** (not Consumer or Gaming).
- Confirm the app is linked to the correct Business Portfolio.

**Token generates but has no Page permissions**
- Verify the System User has been assigned the Page as an asset with at least **Create Content** permission.
- Confirm the Page is claimed by the Business Portfolio under **Business Settings > Accounts > Pages**.

**`pages_manage_posts` permission not available in the dropdown**
- The app may need to go through App Review for this permission if it is in Live mode. Switch the app to **Development mode** for internal/testing use, or submit for review for production use.

**Page Access Token is missing from `/me/accounts` response**
- The System User must be explicitly assigned the Page as an asset (Step 3). Simply being an admin of the Business Portfolio is not sufficient.
