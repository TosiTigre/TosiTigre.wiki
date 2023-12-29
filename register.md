* register page
* <img width="338" alt="Ekran görüntüsü 2023-12-28 151705" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/2c0dca89-ac60-4df0-8ff1-e97fc4b31c38">
___
* register d0 b0 f0
* Task   -> register sayfası
* Info   -> bütün alanlar zorunludur
* Use    -> User tablosunu içermektedir.
* Method -> **POST**

***

**request:**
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