
## Patient

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fhir: <http://hl7.org/fhir/>

SELECT * WHERE {
  ?sub a fhir:Patient .
  ?sub fhir:Patient.gender [fhir:value ?gender ] .
  ?sub fhir:Patient.birthDate [fhir:value ?birthDate ] .
} 
LIMIT 10


```


## Condition


```sparql

PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fhir: <http://hl7.org/fhir/>

SELECT DISTINCT ?patient WHERE {

{
        ?condition a fhir:Condition .
 	?condition	fhir:Condition.subject	?patient .
	?condition	fhir:Condition.code	[fhir:CodeableConcept.coding [ fhir:Coding.code	[ fhir:value	?code  ] ] ].
	FILTER (str(?code) = '1532007' || str(?code) = '195655000' || str(?code) = '195656004' || str(?code) = '195657008' || str(?code) = '195658003' || str(?code) = '195659006' || str(?code) = '195660001' || str(?code) = '195662009' || str(?code) = '232399005' || str(?code) = '232400003' || str(?code) = '363746003' || str(?code) = '40766000' || str(?code) = '43878008' || str(?code) = '58031004' || str(?code) = 'J02.0' || str(?code) = 'J02.8' || str(?code) = 'J02.9'  )
	?condition	fhir:Condition.code	[fhir:CodeableConcept.coding [ fhir:Coding.system	[ fhir:value	?system  ] ] ].
	FILTER (str(?system) = 'SNOMED' || str(?system) = 'ICD10CM' )

}
UNION
{
 	?condition a fhir:Condition .
        ?condition	fhir:Condition.code	[fhir:CodeableConcept.coding [ fhir:Coding.code	[ fhir:value	?code  ] ] ].
	FILTER (str(?code) = '10629271000119107' || str(?code) = '17741008' || str(?code) = '195666007' || str(?code) = '195668008' || str(?code) = '195669000' || str(?code) = '195670004' || str(?code) = '195671000' || str(?code) = '195672007' || str(?code) = '195673002' || str(?code) = '195676005' || str(?code) = '195677001' || str(?code) = '302911003' || str(?code) = 'J03.00' || str(?code) = 'J03.01' || str(?code) = 'J03.80' || str(?code) = 'J03.81' || str(?code) = 'J03.90' || str(?code) = 'J03.91'  )
	?condition	fhir:Condition.code	[fhir:CodeableConcept.coding [ fhir:Coding.system	[ fhir:value	?system  ] ] ].
	FILTER (str(?system) = 'SNOMED' || str(?system) = 'ICD10CM' )

}
}

```

## Union 

```sparql

PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fhir: <http://hl7.org/fhir/>

SELECT DISTINCT ?patient WHERE {
{
 	?condition	fhir:Condition.subject	?patient .
	?condition	fhir:Condition.code	?coding_code .
	?coding_code	fhir:Coding.code	?bn_code .
	?bn_code	fhir:value	?code .
	FILTER (str(?code) = '1532007' || str(?code) = '195655000' || str(?code) = '195656004' || str(?code) = '195657008' || str(?code) = '195658003' || str(?code) = '195659006' || str(?code) = '195660001' || str(?code) = '195662009' || str(?code) = '232399005' || str(?code) = '232400003' || str(?code) = '363746003' || str(?code) = '40766000' || str(?code) = '43878008' || str(?code) = '58031004' || str(?code) = 'J02.0' || str(?code) = 'J02.8' || str(?code) = 'J02.9'  )
	?coding_code	fhir:Coding.system	?bn_system .
	?bn_system	fhir:value	?system .
	FILTER (str(?system) = 'SNOMED' || str(?system) = 'ICD10CM' )

}
UNION
{
 	?condition	fhir:Condition.subject	?patient .
	?condition	fhir:Condition.code	?coding_code .
	?coding_code	fhir:Coding.code	?bn_code .
	?bn_code	fhir:value	?code .
	FILTER (str(?code) = '10629271000119107' || str(?code) = '17741008' || str(?code) = '195666007' || str(?code) = '195668008' || str(?code) = '195669000' || str(?code) = '195670004' || str(?code) = '195671000' || str(?code) = '195672007' || str(?code) = '195673002' || str(?code) = '195676005' || str(?code) = '195677001' || str(?code) = '302911003' || str(?code) = 'J03.00' || str(?code) = 'J03.01' || str(?code) = 'J03.80' || str(?code) = 'J03.81' || str(?code) = 'J03.90' || str(?code) = 'J03.91'  )
	?coding_code	fhir:Coding.system	?bn_system .
	?bn_system	fhir:value	?system .
	FILTER (str(?system) = 'SNOMED' || str(?system) = 'ICD10CM' )

}
}

```