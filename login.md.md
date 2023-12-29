* login page
* <img width="328" alt="Ekran görüntüsü 2023-12-29 083308" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/6f6a9af8-d01e-4307-a9b4-dfc466f726ac">
___
register d0 b0 f0
* Task   -> login sayfası
* Info   -> bütün alanlar zorunludur
* Use    -> User tablosunu içermektedir.
* Method -> **POST**

***

* **request:**
```json
{
    "email": "string"
    "phoneNumber": "string"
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