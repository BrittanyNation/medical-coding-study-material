# OB Coding Study Notes

Obstetrics and gynecology coding is the specialty goal at the end of this path: CPC first, then the AAPC COBGC (Certified Obstetrics and Gynecology Coder) credential after real OB/GYN coding experience. These are the study notes for how OB coding works.

## The global OB package (CPT 2026, deleted Jan. 1, 2027)

Most routine prenatal care is not billed visit by visit. It is billed as a **global OB package**: one code that covers the routine antepartum visits, the delivery, and the postpartum care for an uncomplicated pregnancy. The full package code for a vaginal delivery is 59400. The package only works when the same provider or group provides the whole course of care.

**This whole section is the CPT 2026 way.** The global package codes are deleted on Jan. 1, 2027. Keep them for 2026 dates of service, for the CPC exam's 2026 examples, and for transition cases below. The 2027 way is in its own section further down.

When a patient gets only part of the care from one provider, the package breaks into pieces:

- **59425**: antepartum care only, 4 to 6 visits
- **59426**: antepartum care only, 7 or more visits
- Fewer than 4 visits: bill each visit with the regular evaluation and management codes instead
- Delivery only and postpartum only codes exist for the provider who did just that part

## Maternity care from Jan. 1, 2027: four phases

The AMA restructured maternity care for CPT 2027. Instead of one global code for nine months of care, each phase is reported on its own:

- **Antepartum care:** every antepartum care code is deleted, including 59425 and 59426. Each prenatal encounter is reported with the evaluation and management (E/M) code that fits the setting (office, telemedicine, home, or hospital), using normal E/M rules.
- **Labor management:** a new code family, reported once per calendar date. **59080** initial day, straightforward; **59081** initial day, complex; **59082** subsequent day, straightforward; **59083** subsequent day, complex.
- **Delivery care:** delivery only; labor management is coded separately. **59431** vaginal delivery; **59432** vaginal delivery after previous cesarean (VBAC); **59502** cesarean delivery, primary; **59503** cesarean delivery, repeat; **59504** hysterectomy after cesarean delivery. Third and fourth degree repair codes **59433** and **59434** are new and separate.
- **Postpartum care:** every postpartum care code is deleted, including 59430. Care on the delivery date is included in the delivery code; care on a later date is reported per encounter with E/M codes. **59623**, uterine tamponade, is a new postpartum procedure code.

In total, CPT 2027 deletes 17 maternity codes (59050, 59400, 59409, 59410, 59425, 59426, 59430, 59510, 59514, 59515, 59525, 59610, 59612, 59614, 59618, 59620, 59622), adds 12, and revises 6 (59051, 59300, 59412, 59414, 59898, 59899).

### Transition: a pregnancy that spans 2026 and 2027

Care is coded by the calendar year it happens in:

- 2026 antepartum visits: 1 to 3 visits, each an E/M code; 4 to 6 visits, 59425; 7 or more, 59426.
- 2027 antepartum visits: an E/M code for each encounter.
- A delivery in 2026 is billed with the 2026 global code (for example 59400), even if postpartum care falls in 2027. Postpartum services on or after Jan. 1, 2027 may be reported separately with the appropriate E/M code and modifier TH, per AMA transition guidance; check the payer's own transition policy.
- Continuous labor management spanning Dec. 31, 2026 and Jan. 1, 2027 is one service, reported once on one of the two dates.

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
- From Jan. 1, 2027: the delivery code covers delivery only, labor management is coded separately per day (59080 to 59083), and postpartum care after the delivery date is an E/M code per encounter

## Worked example: routine prenatal visit at 24 weeks

A patient in her first pregnancy, all normal so far, comes in for a routine prenatal visit at 24 weeks. She has her anatomy ultrasound and her glucose screen at this visit.

**Diagnoses (Box 21)**

- A: Z34.02, supervision of normal first pregnancy, second trimester
- B: Z3A.24, 24 weeks of gestation
- C: Z36.3, encounter for antenatal screening for malformations

**Service lines (Box 24)**

| Line | CPT | Pointer | Why |
| --- | --- | --- | --- |
| 1 | 59425, antepartum care only, 4 to 6 visits (2026 dates of service) | A, B | Routine prenatal supervision at 24 weeks |

The same visit with a **2027** date of service is coded differently: the antepartum line becomes an office E/M code (for example 99213, chosen by medical decision making or time) pointing to A and B, because 59425 is deleted. The ultrasound and glucose lines do not change; antepartum procedures and imaging are still reported separately in 2027.
| 2 | 76805, anatomy ultrasound | A, B, C | The scan is the malformation screening |
| 3 | 82950, glucose screening | A, B | Routine screening at this stage of pregnancy |

## Practice questions

**1. (2026)** A patient receives all of her routine prenatal care, delivery, and postpartum care from the same practice, with no complications. Why is one global package code billed instead of separate visit codes?

**2.** What does the final character of Z34.02 tell the payer, and which companion code states the exact week of pregnancy?

**3.** A pregnancy develops a complication in the second trimester. Does the claim stay in the Z34 series? What changes?

**4. (2026)** A patient transfers care after 5 prenatal visits with her first provider. Which antepartum code does the first provider bill, and why not the global package?

**5. (2027)** A patient has 5 prenatal visits in 2026, more prenatal visits in 2027, and delivers in February 2027. How is her care reported across the two years?

### Answers

**1.** Because the global OB package is defined that way: one code covers the routine antepartum visits, the delivery, and postpartum care when the same provider or group provides the full course of uncomplicated care.

**2.** The final character states the trimester: 2 means second trimester. The exact week is stated by the Z3A code, such as Z3A.24 for 24 weeks.

**3.** No. A complication moves the coding into Chapter 15, the O codes, sequenced first, with the trimester character on the O code and Z3A added for the weeks of gestation. Z34 is only for supervision of a normal pregnancy.

**4.** The first provider bills 59425, antepartum care only for 4 to 6 visits. The global package cannot be billed because that provider did not provide the delivery and postpartum care. In 2027 the same transfer is reported with an E/M code for each of the 5 visits, because the antepartum only codes are deleted.

**5.** By calendar year. The 2026 visits are reported with 59425 (5 visits is the 4 to 6 range). Each 2027 prenatal visit is an E/M code. Labor management is reported per day with 59080 to 59083, and the delivery with 59431 or 59432 for vaginal, or 59502 or 59503 for cesarean. Postpartum care after the delivery date is an E/M code per encounter.
