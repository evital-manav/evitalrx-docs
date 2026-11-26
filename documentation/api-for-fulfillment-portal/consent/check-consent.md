---
description: To check if the user has given consent to the client.
---

# Check Consent

This API tells the client if the user has given consent. Call it before making the cart. If the consent is needed, it gives a link where the user gives the consent with an OTP.

## Check the consent of the user

<mark style="color:green;">`POST`</mark> [`{{apiUrl}}fulfillment/consent/check`](https://ews-staging-api-product.portal-evital.com/v1/fulfillment/consent/check)

> In API request, You need to pass either provide **patient\_id** or **mobile & patient\_name**.

#### Things to know

This API is the first step of the user consent flow. It tells the client if the user has allowed the client to place orders for the user.

1. Call this API before making the cart for the user.
2. If the user has already given the consent, the API lets the client go ahead. The same happens if the client does not need the consent of the user.
3. If the user has not given the consent yet, the API does not let the client go ahead and gives a link instead.
4. The client opens the link for the user. The user confirms with an OTP sent to the user's mobile number and allows the consent.
5. The user is then sent back to the client. The client calls this API again to confirm the consent and goes ahead with the order.
6. Checkout V3 and Place Order V3 also check the consent. If it is missing, they stop and give the same **User consent required** answer with a link.
7. The consent stays valid for a fixed time. After that the user gives the consent again with the same flow.

The link works only for a short time. If it expires, call this API again to get a new link.

#### Request Body

| Name                                          | Type   | Description                                                                                                                    |
| --------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------ |
| apikey<mark style="color:red;">\*</mark>      | String | Authentication token                                                                                                           |
| patient\_id<mark style="color:red;">\*</mark> | String | <p>Id to uniquely identify the user (patient).<br><br>if mobile and patient_name is provided, then patient_id is optional.</p> |
| mobile                                        | String | Mobile number of the user (10 digits)                                                                                          |
| patient\_name                                 | String | Name of the user. Required when mobile is provided.                                                                            |

#### Response Data

| Name               | Type   | Description                                                                               |
| ------------------ | ------ | ----------------------------------------------------------------------------------------- |
| consent\_status    | String | `active` when the consent is given, `not_required` when the client does not need consent. |
| consent\_id        | String | Encrypted id of the consent. Only when the consent is active.                             |
| patient\_id        | String | Encrypted id of the user. Use it in the other APIs.                                       |
| consent\_end\_date | String | Date and time till when the consent is valid. Only when the consent is active.            |
| error\_slug        | String | `consent_required` when the user has to give the consent.                                 |
| consent\_url       | String | Link to open for the user to give the consent. Only when the consent is required.         |
| link\_expires\_in  | Number | Seconds for which the link works (600). Only when the consent is required.                |

{% tabs %}
{% tab title="200: OK Consent active" %}
```json
{
    "status_code": "1",
    "status_message": "Consent active",
    "datetime": "2026-11-26 10:23:10",
    "version": "1.1.935",
    "data": {
        "consent_status": "active",
        "consent_id": "SDgsTbDINsO4GlimOv6HiA==",
        "patient_id": "smFVksMpmVw1TuSitwVvWw==",
        "consent_end_date": "2026-12-26 10:23:09"
    }
}
```
{% endtab %}

{% tab title="200: OK Consent not required" %}
```json
{
    "status_code": "1",
    "status_message": "Consent not required",
    "datetime": "2026-11-26 10:23:08",
    "version": "1.1.935",
    "data": {
        "consent_status": "not_required"
    }
}
```
{% endtab %}

{% tab title="200: OK User consent required" %}
```json
{
    "status_code": "0",
    "status_message": "User consent required",
    "datetime": "2026-11-26 10:23:07",
    "version": "1.1.935",
    "data": {
        "error_slug": "consent_required",
        "patient_id": "smFVksMpmVw1TuSitwVvWw==",
        "consent_url": "https://connector.mypillo.in/consent/eJwtjd1ugjAYhv%2FFSrNJi...",
        "link_expires_in": 600
    }
}
```
{% endtab %}

{% tab title="200: OK Invalid params" %}
```json
{
    "status_code": "0",
    "status_message": "provide Patient ID or Patient's Mobile with Patient name",
    "datetime": "2026-11-26 10:23:08",
    "version": "1.1.935",
    "data": null
}
```

Other messages of this type:

* `provide Patient name with Patient's Mobile` : mobile is sent without patient\_name.
* `provide either Patient ID or Patient's Mobile with Patient name` : patient\_id and mobile are sent together.
* `Mobile length must be at least 10 characters long` : mobile is not valid.
{% endtab %}

{% tab title="200: OK Patient not found" %}
```json
{
    "status_code": "0",
    "status_message": "Patient not found",
    "datetime": "2026-11-26 10:23:08",
    "version": "1.1.935",
    "data": {}
}
```
{% endtab %}
{% endtabs %}
