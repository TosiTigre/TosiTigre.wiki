* reset password page

* <img width="326" alt="Ekran görüntüsü 2023-12-29 084427" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/6f5c0c70-0205-4b18-a319-3f14362700b6">
___
register d0 b0 f0
* Task   -> parola sıfırlama sayfası
* Info   -> register ve login sayfalarına bağlantısı vardır 
* Use    -> User tablosunu içermektedir.
* Method -> **POST**

***

* **request:**
```json
{
    "email": "string"
}
```
***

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