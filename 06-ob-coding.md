# OB Coding Study Notes

Obstetrics and gynecology coding is the specialty goal at the end of this path: CPC first, then the AAPC COBGC (Certified Obstetrics and Gynecology Coder) credential after real OB/GYN coding experience. These are the study notes for how OB coding works.

## The global OB package

Most routine prenatal care is not billed visit by visit. It is billed as a **global OB package**: one code that covers the routine antepartum visits, the delivery, and the postpartum care for an uncomplicated pregnancy. The full package code for a vaginal delivery is 59400. The package only works when the same provider or group provides the whole course of care.

When a patient gets only part of the care from one provider, the package breaks into pieces:

- **59425**: antepartum care only, 4 to 6 visits
- **59426**: antepartum care only, 7 or more visits
- Fewer than 4 visits: bill each visit with the regular evaluation and management codes instead
- Delivery only and postpartum only codes exist for the provider who did just that part

## Routine prenatal visits and the Z codes

Routine supervision of a normal pregnancy is coded with the **Z34 series**:

- Z34.0: supervision of normal first pregnancy
- Z34.8: supervision of other normal pregnancy
- Z34.9: supervision of normal pregnancy, unspecified

The fifth character gives the trimester. For example, **Z34.02** is supervision of a normal first pregnancy in the second trimester.

Two companion codes travel with nearly every OB claim:

- **Z3A series**: weeks of gestation. Z3A.24 means 24 completed weeks. This code states exactly how far along the pregnancy is.
- **Z36 series**: encounters for antenatal screening. Z36.3 is screening for malformations, which is the code that supports the anatomy ultrasound.

## Tests and procedures inside prenatal care

- **76805**: ultrasound of the pregnant uterus, the standard anatomy exam, usually done around 18 to 22 weeks
- **82950**: glucose screening test, the one hour screen for gestational diabetes, usually done around 24 to 28 weeks

Both point back to the pregnancy codes on the claim. The ultrasound points to Z36.3 as well, because screening for malformations is the reason it was ordered.

## ICD-10 Chapter 15: the O codes

Chapter 15 of ICD-10-CM holds the pregnancy, childbirth, and puerperium codes, the **O codes**. They describe complications and conditions of pregnancy rather than normal supervision. Key rules:

- O codes are used only on the mother's record, never on the newborn's
- Most O codes need a character that states the **trimester**: 1 for first, 2 for second, 3 for third, and 9 for unspecified
- Some O codes need a seventh character identifying the fetus in a multiple gestation
- When a pregnancy has a complication, the O code is sequenced first, and Z3A is added to state the weeks of gestation

The contrast to remember: a normal pregnancy with no complications is a Z34 story. A pregnancy with a complication is an O code story.

## Delivery and postpartum basics

- The delivery code depends on the route: vaginal delivery or cesarean delivery, and on whether the same provider also gave the antepartum and postpartum care
- A global package already includes one routine postpartum visit period; complications after delivery are coded and billed separately when documentation supports them
- Postpartum codes from the Z39 series describe encounters for maternal postpartum care and examination

## Worked example: routine prenatal visit at 24 weeks

A patient in her first pregnancy, all normal so far, comes in for a routine prenatal visit at 24 weeks. She has her anatomy ultrasound and her glucose screen at this visit.

**Diagnoses (Box 21)**

- A: Z34.02, supervision of normal first pregnancy, second trimester
- B: Z3A.24, 24 weeks of gestation
- C: Z36.3, encounter for antenatal screening for malformations

**Service lines (Box 24)**

| Line | CPT | Pointer | Why |
| --- | --- | --- | --- |
| 1 | 59425, antepartum care only, 4 to 6 visits | A, B | Routine prenatal supervision at 24 weeks |
| 2 | 76805, anatomy ultrasound | A, B, C | The scan is the malformation screening |
| 3 | 82950, glucose screening | A, B | Routine screening at this stage of pregnancy |

## Practice questions

**1.** A patient receives all of her routine prenatal care, delivery, and postpartum care from the same practice, with no complications. Why is one global package code billed instead of separate visit codes?

**2.** What does the final character of Z34.02 tell the payer, and which companion code states the exact week of pregnancy?

**3.** A pregnancy develops a complication in the second trimester. Does the claim stay in the Z34 series? What changes?

**4.** A patient transfers care after 5 prenatal visits with her first provider. Which antepartum code does the first provider bill, and why not the global package?

### Answers

**1.** Because the global OB package is defined that way: one code covers the routine antepartum visits, the delivery, and postpartum care when the same provider or group provides the full course of uncomplicated care.

**2.** The final character states the trimester: 2 means second trimester. The exact week is stated by the Z3A code, such as Z3A.24 for 24 weeks.

**3.** No. A complication moves the coding into Chapter 15, the O codes, sequenced first, with the trimester character on the O code and Z3A added for the weeks of gestation. Z34 is only for supervision of a normal pregnancy.

**4.** The first provider bills 59425, antepartum care only for 4 to 6 visits. The global package cannot be billed because that provider did not provide the delivery and postpartum care.
