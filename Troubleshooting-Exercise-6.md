# Exercise 6

**Method**: POST

**URL**: https://fhir-open.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d/Patient

**Headers**: 
* Accept: application/fhir+json
* Content-Type: application/fhir+json

**Body**: 

    {
      "resourceType": "Patient",
      "identifier": [
        {
          "assigner": {
            "reference": "Organization/675844"
          }
        }
      ],
      "active": true,
      "name": [
        {
          "use": "official",
          "family": "Wolf",
          "given": [
            "Person",
            "Name"
          ],
          "period": {
            "start": "2010-05-17T14:54:31.000Z"
          }
        },
        {
          "use": "usual",
          "given": [
            "Bigby"
          ],
          "period": {
            "start": "2012-05-22T15:45:50.000Z"
          }
        }
      ],
      "telecom": [
        {
          "system": "phone",
          "value": "8168229121",
          "use": "home",
          "period": {
            "start": "2012-05-17T15:33:18.000Z"
          }
        }
      ],
      "gender": "male",
      "birthDate": "1990-09-15",
      "address": [
        {
          "use": "home",
          "line": [
            "121212 Metcalf Drive",
            "Apartment 404"
          ],
          "city": "Kansas City",
          "district": "Jackson",
          "state": "KS",
          "postalCode": "64199",
          "country": "United States of America",
          "period": {
            "start": "2012-05-17T15:33:18.000Z"
          }
        }
      ],
      "communication": [
        {
          "language": {
            "coding": [
              {
                "system": "urn:ietf:bcp:47",
                "code": "en",
                "display": "English"
              }
            ],
            "text": "English"
          },
          "preferred": true
        }
      ],
      "generalPractitioner": [
        {
          "reference": "Practitioner/4122622"
        }
      ]
    }