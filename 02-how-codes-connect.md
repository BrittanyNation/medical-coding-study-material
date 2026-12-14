# How Codes Connect: Diagnosis Pointers and Medical Necessity

Codes do not sit on a claim as a loose list. They connect, and the connection is what gets a claim paid.

## The core idea

Every procedure line on a claim must point back to the diagnosis that makes that service medically necessary. The diagnosis (ICD-10-CM) is the reason. The procedure (CPT) is the action. If no diagnosis on the claim explains why the action was taken, the payer denies the line.

This is called **medical necessity**: the service must match the condition being treated.

## Where the connection lives on the form

On the CMS-1500 claim form:

- **Box 21** lists the diagnoses, labeled A, B, C, D, and so on.
- **Box 24** lists the service lines. Column **24E** on each line holds the diagnosis pointer: the letter (or letters) from Box 21 that justify that line.

So each service line carries its own pointer back to its reason. A coder checks every line: does this pointer point to a diagnosis that truly supports this service?

## Worked example 1: diabetes follow up

James, 52, comes in for a diabetes follow up visit. He also has hypertension.

**Box 21 diagnoses**

- A: E11.9, Type 2 diabetes mellitus without complications
- B: I10, Essential hypertension

**Box 24 service lines**

| Line | CPT | What it is | Pointer (24E) | Why |
| --- | --- | --- | --- | --- |
| 1 | 99213 | Established patient office visit | A, B | The visit addressed both conditions |
| 2 | 83036 | Hemoglobin A1c lab test | A | The A1c monitors diabetes, so it points to E11.9 only |

Notice line 2. The A1c has nothing to do with hypertension, so it points only to A. If the pointer were missing, or pointed only to hypertension, the payer would deny the lab as not medically necessary.

## Worked example 2: OB prenatal visit at 24 weeks

A patient comes in for a routine prenatal visit at 24 weeks of a normal pregnancy. She gets her anatomy ultrasound and her glucose screening test.

**Box 21 diagnoses**

- A: Z34.02, Encounter for supervision of normal first pregnancy, second trimester
- B: Z3A.24, 24 weeks of gestation
- C: Z36.3, Encounter for antenatal screening for malformations

**Box 24 service lines**

| Line | CPT | What it is | Pointer (24E) | Why |
| --- | --- | --- | --- | --- |
| 1 | 59425 | Antepartum care only, 4 to 6 visits | A, B | The visit is prenatal supervision at 24 weeks |
| 2 | 76805 | Ultrasound, pregnant uterus, standard anatomy exam | A, B, C | The anatomy scan is the malformation screening the Z36.3 code describes |
| 3 | 82950 | Glucose screening test | A, B | Routine screening done as part of prenatal care at this stage of pregnancy |

## The rule to remember

Before any claim goes out, walk every service line and ask one question: **what diagnosis on this claim makes this service necessary, and does the pointer say so?** If the answer is missing, the line is not ready.
