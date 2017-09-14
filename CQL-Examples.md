## CQL2SPARQL Transformation Example
### CQL Header

```xml
using FHIR

valueset "Acute Pharyngitis": '2.16.840.1.113883.3.464.1003.102.12.1011'
valueset "Acute Tonsillitis": '2.16.840.1.113883.3.464.1003.102.12.1012'
valueset "Ambulatory/ED Visit": '2.16.840.1.113883.3.464.1003.101.12.1061'
valueset "Antibiotic Medications": '2.16.840.1.113883.3.464.1003.196.12.1001'
valueset "Group A Streptococcus Test": '2.16.840.1.113883.3.464.1003.198.12.1012'

parameter MeasurementPeriod Interval<DateTime>

context Patient

```

### define InDemographic

```XML

define InDemographic:
    AgeInYearsAt(start of MeasurementPeriod) >= 2 and AgeInYearsAt(start of MeasurementPeriod) < 18
```

**SPARQL**

```XML

    ?patient	fhir:Patient.birthDate	?bn_birthdate .
    ?bn_birthdate		fhir:value	?birthdate .
    FILTER ( (YEAR(?birthdate) - YEAR("2010-01-01")) >=  2&&  (YEAR(?birthdate) - YEAR("2010-01-01")) <  18)  
```
### define Pharyngitis

```XML

define Pharyngitis:
    [Condition: "Acute Pharyngitis"] union [Condition: "Acute Tonsillitis"]
```
**SPARQL**

```XML
{ ?condition	fhir:Condition.subject	?patient .
?condition	fhir:Condition.code	?coding_code .
?coding_code	fhir:Coding.code	?bn_code .
?bn_code	fhir:value	?code .
FILTER (str(?code) = '1532007' || str(?code) = '195655000' || str(?code) = '195656004' || str(?code) = '195657008' || str(?code) = '195658003' || str(?code) = '195659006' || str(?code) = '195660001' || str(?code) = '195662009' || str(?code) = '232399005' || str(?code) = '232400003' || str(?code) = '363746003' || str(?code) = '40766000' || str(?code) = '43878008' || str(?code) = '58031004' || str(?code) = 'J02.0' || str(?code) = 'J02.8' || str(?code) = 'J02.9'  )
?coding_code	fhir:Coding.code	?bn_system .
?bn_system	fhir:value	?system .
FILTER (str(?system) = 'SNOMEDCT' || str(?system) = 'ICD10CM' )
}
UNION
{ ?condition	fhir:Condition.subject	?patient .
?condition	fhir:Condition.code	?coding_code .
?coding_code	fhir:Coding.code	?bn_code .
?bn_code	fhir:value	?code .
FILTER (str(?code) = '10629271000119107' || str(?code) = '17741008' || str(?code) = '195666007' || str(?code) = '195668008' || str(?code) = '195669000' || str(?code) = '195670004' || str(?code) = '195671000' || str(?code) = '195672007' || str(?code) = '195673002' || str(?code) = '195676005' || str(?code) = '195677001' || str(?code) = '302911003' || str(?code) = 'J03.00' || str(?code) = 'J03.01' || str(?code) = 'J03.80' || str(?code) = 'J03.81' || str(?code) = 'J03.90' || str(?code) = 'J03.91'  )
?coding_code	fhir:Coding.code	?bn_system .
?bn_system	fhir:value	?system .
FILTER (str(?system) = 'SNOMEDCT' || str(?system) = 'ICD10CM' )
}

```

## An Example of CQL Using FHIR

```xml
library CMS146 version '2'

/* CMS 146v2
 *
 * ============================================================================
 * QDM Logic
 * ============================================================================
 * Initial Patient Population =
 *     AND: "Patient Characteristic Birthdate: birth date" >= 2 year(s) starts before start of "Measurement Period"
 *     AND: "Patient Characteristic Birthdate: birth date" < 18 year(s) starts before start of "Measurement Period"
 *     AND:
 *         AND: "Occurrence A of Encounter, Performed: Ambulatory/ED Visit" during "Measurement Period"
 *         AND: "Medication, Order: Antibiotic Medications" <= 3 day(s) starts after start of "Occurrence A of Encounter, Performed: Ambulatory/ED Visit"
 *         AND:
 *             OR: "Occurrence A of Encounter, Performed: Ambulatory/ED Visit" during
 *                 OR: "Occurrence A of Diagnosis, Active: Acute Pharyngitis"
 *                 OR: "Occurrence A of Diagnosis, Active: Acute Tonsillitis"
 *             OR:
 *                 OR: "Occurrence A of Diagnosis, Active: Acute Pharyngitis"
 *                 OR: "Occurrence A of Diagnosis, Active: Acute Tonsillitis"
 *                 starts during "Occurrence A of Encounter, Performed: Ambulatory/ED Visit"
 *
 * Denominator =
 *     AND: "Initial Patient Population"
 *
 * Denominator Exclusions =
 *     AND: "Medication, Active: Antibiotic Medications" <= 30 day(s) starts before start of
 *         OR: "Occurrence A of Diagnosis, Active: Acute Pharyngitis"
 *         OR: "Occurrence A of Diagnosis, Active: Acute Tonsillitis"
 *
 * Numerator =
 *     AND:
 *         OR: "Laboratory Test, Result: Group A Streptococcus Test (result)" <= 3 day(s) starts before or during "Occurrence A of Encounter, Performed: Ambulatory/ED Visit"
 *         OR: "Laboratory Test, Result: Group A Streptococcus Test (result)" <= 3 day(s) starts after end of "Occurrence A of Encounter, Performed: Ambulatory/ED Visit"
 *
 * Denominator Exceptions =
 *     None
 * ============================================================================
 */

using FHIR

valueset "Acute Pharyngitis": '2.16.840.1.113883.3.464.1003.102.12.1011'
valueset "Acute Tonsillitis": '2.16.840.1.113883.3.464.1003.102.12.1012'
valueset "Ambulatory/ED Visit": '2.16.840.1.113883.3.464.1003.101.12.1061'
valueset "Antibiotic Medications": '2.16.840.1.113883.3.464.1003.196.12.1001'
valueset "Group A Streptococcus Test": '2.16.840.1.113883.3.464.1003.198.12.1012'

parameter MeasurementPeriod Interval<DateTime>

context Patient

define InDemographic:
    AgeInYearsAt(start of MeasurementPeriod) >= 2 and AgeInYearsAt(start of MeasurementPeriod) < 18

define Pharyngitis:
    [Condition: "Acute Pharyngitis"] union [Condition: "Acute Tonsillitis"]

define Antibiotics:
    [MedicationRequest: "Antibiotic Medications"]

define MeasurementPeriodEncounters:
    [Encounter: "Ambulatory/ED Visit"] E
        where InDemographic and Interval[E.period."start".value, E.period."end".value] during MeasurementPeriod

define PharyngitisEncounters:
    MeasurementPeriodEncounters E
        with Pharyngitis P
            such that Interval[P.onsetDateTime.value, P.abatementDateTime.value] includes Interval[E.period."start".value, E.period."end".value]
                or P.onsetDateTime.value in E.period
        with Antibiotics A such that A.dateWritten 3 days or less after start of E.period

define PharyngitisWithPriorAntibiotics:
    Pharyngitis P
        with Antibiotics A such that A.dateWritten 30 days or less before P.onsetDateTime

define ExcludedEncounters:
    PharyngitisEncounters E
        with PharyngitisWithPriorAntibiotics P
            such that Interval[P.onsetDateTime, P.abatementDate] includes E.period
                or P.onsetDateTime in E.period

define StrepTestEncounters:
    PharyngitisEncounters E
        with [DiagnosticReport: "Group A Streptococcus Test"] T
            such that T.result is not null
                and T.issued in Interval[start of E.period - 3 days, end of E.period + 3 days]






```


## Userful Links

* https://github.com/cqframework/clinical_quality_language
* https://stackoverflow.com/questions/26252591/mac-os-x-and-multiple-java-versions