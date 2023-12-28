<img width="338" alt="Ekran görüntüsü 2023-12-28 151705" src="https://github.com/TosiTigre/TosiTigre/assets/144664733/8763be85-843d-44bb-accc-8bcd37c60296">


register d0 b0 f0

Task-> register sayfası

Info -> KYC onayı yoksa bir çok sayfayı görüntülemeyez.

Use -> Sıgn Up tablosunu içermektedir.

Method-> POST

Request:
```
{

"firstName" : "string"

"lastName" : <string>

"legalEntityName" : <string>,

"countryOfIncorporation" : <string>,

"registrationNumber" : <integer>,

"companyAddress" : <string>,

"email" : <string>,

"phone" : <string>,

"password" : <string>,

“agreePolicyAML”: <boolean>, //default false
“agreeTermsOfUsePrivacyPolicy”: <boolean>, //default false
}
```
