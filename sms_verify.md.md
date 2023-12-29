
* register page
* <img width="369" alt="Ekran görüntüsü 2023-12-29 085252" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/0013a04d-7f53-4848-aa1f-27c82096196a">

___
* register d0 b0 f0
* Task   -> sms verify sayfası
* Info   -> sms doğrulama sayfası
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