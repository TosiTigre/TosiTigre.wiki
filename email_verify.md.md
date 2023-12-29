* email_verify page
* <img width="369" alt="Ekran görüntüsü 2023-12-29 085225" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/e018fb91-8257-4509-9f9d-323e3c661907">

___
* register d0 b0 f0
* Task   -> verify sayfası
* Info   -> sayılardan oluşan bir doğrulama kodu girilebilir
* Use    -> User tablosunu içermektedir.
* Method -> **POST**

***

* **request:**
```json
{
    "verificationCode": "string"
}
```
***
*
* **response**
```json
{
    "message": "User added successfully",
    "data": {
        "username": "",
        "passwordHash": "$2b$10$6bIhjl/9QB1GvanoOlnj5kZWB7K5WtTnj2S4OXyD6Qmv5hUW",
        "email": "gurg22@gmail.com",
        "phoneNumber": "+",
        "firstName": "",
        "lastName": "",
        "legalEntityName": "",
        "countryOfIncorporation": "",
        "registrationNumber": "@.com",
        "companyAddress": "",
        "AMLAgreementStatus": true,
        "termsPrivacyAgreementStatus": true,
        "verificationCode": "9fbe1aebd528",
        "updatedOn": "2023-12-28T12:13:46.000Z",
        "roleId": null,
        "confirmPassword": null,
        "createOn": "2023-12-28T12:13:46.000Z",
        "isActive": true,
        "isDelete": false,
        "id": 2,
        "isMember": false,
        "KYCStatus": false,
        "isEmailVerified": false,
        "isPhoneVerified": false
    },

    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ik..."
}
```
***