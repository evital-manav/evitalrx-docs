---
description: To cancel (revoke) the consent given by the user.
---

# Revoke Consent

This API cancels the active consent of the user for the client. After this, the client can not make checkout or place order for this user until the user gives the consent again.

## Revoke the consent of the user

<mark style="color:green;">`POST`</mark> [`{{apiUrl}}fulfillment/consent/revoke`](https://ews-staging-api-product.portal-evital.com/v1/fulfillment/consent/revoke)

> In API request, You need to pass either **patient\_id** or **mobile**.

#### Things to know

This API stops the client from placing orders for a user. Use it when the user does not want to allow the client any more.

1. Call this API with the `patient_id` or the mobile number of the user.
2. The consent of the user with your client is cancelled. Only a consent which is active can be revoked. The consent of the user with other clients is not changed.
3. After this, Checkout V3 and Place Order V3 stop for this user and ask for the consent again.
4. To take the consent again, call the Check Consent API. The user gets a new link and gives the consent again with an OTP.

#### Request Body

| Name                                          | Type   | Description                                                                                                   |
| --------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------- |
| apikey<mark style="color:red;">\*</mark>      | String | Authentication token                                                                                          |
| patient\_id<mark style="color:red;">\*</mark> | String | <p>Id to uniquely identify the user (patient).<br><br>if mobile is provided, then patient_id is optional.</p> |
| mobile                                        | String | Mobile number of the user (10 digits)                                                                         |

#### Response Data

| Name        | Type   | Description                                   |
| ----------- | ------ | --------------------------------------------- |
| consent\_id | String | Encrypted id of the consent which is revoked. |

{% tabs %}
{% tab title="200: OK Consent revoked" %}
```json
{
    "status_code": "1",
    "status_message": "Consent revoked successfully",
    "datetime": "2026-11-26 10:23:10",
    "version": "1.1.935",
    "data": {
        "consent_id": "SDgsTbDINsO4GlimOv6HiA=="
    }
}
```
{% endtab %}

{% tab title="200: OK Consent is not active" %}
```json
{
    "status_code": "0",
    "status_message": "Consent is not active",
    "datetime": "2026-11-26 10:23:10",
    "version": "1.1.935",
    "data": {}
}
```
{% endtab %}

{% tab title="200: OK Patient not found" %}
```json
{
    "status_code": "0",
    "status_message": "Patient not found",
    "datetime": "2026-11-26 10:23:10",
    "version": "1.1.935",
    "data": null
}
```
{% endtab %}

{% tab title="200: OK Invalid params" %}
```json
{
    "status_code": "0",
    "status_message": "provide Patient ID or Patient's Mobile",
    "datetime": "2026-11-26 10:23:10",
    "version": "1.1.935",
    "data": null
}
```

The other message of this type is `provide either Patient ID or Patient's Mobile`, when patient\_id and mobile are sent together.
{% endtab %}
{% endtabs %}
