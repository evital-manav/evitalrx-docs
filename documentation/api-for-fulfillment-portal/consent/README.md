---
description: Get the user's consent before the client places orders for the user.
---

# Consent

User consent is a one-time "yes" of the user, given with an OTP. Before a client can place orders for a user, the user has to allow it. The consent is saved with eVitalRx and stays valid for a fixed number of days (30 days by default, it can be different for each client).

> Consent is turned on only for the clients who need it. For every other client the Consent APIs answer **Consent not required** and all other APIs work exactly as before.

## Flow

1. The client calls the [Check Consent](check-consent.md) API with the user's `patient_id`, or with `mobile` and `patient_name`.
2. If the consent is already active (or it is not required for the client), the API answers with `status_code` **1** and the client goes ahead with the order.
3. If the consent is not given yet, the API answers with `status_code` **0**, the error slug `consent_required` and a `consent_url`. Nothing else runs: no cart is made and no order is placed.
4. The client opens the `consent_url` in the browser or in a WebView. The page shows the client's name and the user's mobile number. The user taps **Send OTP**, types the 4-digit OTP received by SMS and taps **Allow**. The link works for 10 minutes only.
5. The page sends the user back to the return URL of the client (see below).
6. The client calls the Check Consent API again to confirm the consent, and then goes ahead with the order. Do not depend on the return URL alone.
7. **Checkout V3** and **Place Order V3** also check the consent first. If the consent is missing, they stop and give the same **User consent required** response with a new `consent_url`.
8. The client can cancel the consent of a user at any time with the [Revoke Consent](revoke-consent.md) API. The user can give the consent again later with the same flow.

## Return URL

eVitalRx sets the return URL (a https address) for each client. After the user is done, the page opens this URL with the parameters below. The ids are encrypted in the same way as in the other Fulfillment APIs.

| Result                                                 | status      | Other parameters                       |
| ------------------------------------------------------ | ----------- | -------------------------------------- |
| User gave the consent                                  | `success`   | `patient_id`, `consent_id`             |
| Link expired or not valid, or too many wrong OTP tries | `failed`    | `patient_id`, `message` (short reason) |
| User tapped Cancel                                     | `cancelled` | `patient_id`, `message`                |

**Example (consent given):**

```markdown
https://client.example.com/consent-return?status=success&patient_id=smFVksMpmVw1TuSitwVvWw%3D%3D&consent_id=SDgsTbDINsO4GlimOv6HiA%3D%3D
```

**Example (link expired):**

```markdown
https://client.example.com/consent-return?status=failed&patient_id=smFVksMpmVw1TuSitwVvWw%3D%3D&message=Link+has+expired
```
