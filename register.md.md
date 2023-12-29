* register page
* <img width="338" alt="Ekran görüntüsü 2023-12-28 151705" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/2c0dca89-ac60-4df0-8ff1-e97fc4b31c38">
___
* register d0 b0 f0
* Task   -> register sayfası
* Info   -> bütün alanlar zorunludur
* Use    -> User tablosunu içermektedir.
* Method -> **POST**

***

* **request:**
```json
{
    "firstName": "string"
    "lastName": "string"
    "legalEntityName": "string"
    "countryOfIncorporation": "string"
    "registrationNumber": "string"
    "companyAddress": "string"
    "email": "string"
    "phoneNumber": "string"
    "password": "string"
    "AMLAgreementStatus": "boolean" //default false
    "termsPrivacyAgreementStatus": "boolean" //default false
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