---
layout: project
title: 737 MAX Certification Ethics
description: MAE 4300 portfolio essay on who should have stopped the 737 MAX certification
technologies: [Engineering ethics, Safety assessment, Certification]
image: /assets/images/737-max.svg
---

## Background

The Boeing 737 MAX case raises a question that applies to any safety-critical design: **When a safety assessment depends on an operator recognizing and correcting a failure, what evidence should engineers require before signing off?** For the 737 MAX, that meant deciding whether to approve the Maneuvering Characteristics Augmentation System (MCAS), what to tell pilots about it, and when to ask for independent review. My analysis focuses on those decisions before the aircraft entered service, using evidence that was available during development where the public record allows.

## What the safety case assumed

MCAS could command nose-down stabilizer movement based on input from a single angle-of-attack sensor. An erroneous reading could trigger the system, and MCAS could activate again after a pilot used electric trim to counter it. The [House investigation](https://democrats-transportation.house.gov/committee-activity/boeing-737-max-investigation) found that Boeing personnel discussed repeated activation before certification and that an early simulator test exposed a much slower response than the assessment assumed. The [NTSB’s safety recommendations](https://www.ntsb.gov/investigations/AccidentReports/Reports/ASR1901.pdf) later highlighted a related problem: a crew may face several alerts at once, so its response under real workload may differ from its response to an isolated failure.

For this analysis, I use *safe* to mean that the aircraft remains controllable under foreseeable failures without relying on a pilot response that has not been demonstrated under representative conditions. I use *transparent* to mean that regulators receive enough information to challenge the safety case and that flight crews receive enough information to recognize and respond to a failure. These are different from simply meeting a written requirement. The public record does not establish exactly what every engineer or executive knew at each decision point. I therefore focus on what each role should have done once it had credible evidence of an unresolved hazard, rather than assigning motives to individuals.

## Three decisions that should have gone differently

**Testing and approval.** Boeing’s certification engineers should have required further testing before supporting approval. The key question was whether representative crews could recover when an erroneous sensor reading caused repeated commands alongside other alerts. Independent reviewers should have examined both the results and the assumptions behind them. If the aircraft’s controllability still depended on unusually fast recognition or a response that crews could not reliably reproduce, the design should have been changed and retested before approval. A schedule delay would have been a real cost, but pilots and passengers would have borne the risk of proceeding without that evidence.

**Pilot disclosure and training.** The teams responsible for flight manuals and training should have explained how the failure would present itself and given crews a chance to practice recognizing it. Training requirements should have followed from the evidence: if representative simulator trials showed that existing procedures and training were insufficient, simulator training should have been required. Training also could not substitute for fixing a failure that remained too hard to manage reliably. This is where the [ASME Code of Ethics](https://www.asme.org/getmedia/3e165b2b-f7e7-4106-a772-5f0586d2268e/p-15-7-ethics.pdf) matters: confidentiality and loyalty to an employer do not justify withholding information that crews need to protect the public.

**Independent oversight.** Boeing employees acting under delegated FAA authority should have documented unresolved concerns and referred them to the FAA for independent review when the internal process could not resolve them. Delegation can make certification workable, but it creates a conflict when representatives owe duties to the regulator while reporting within the company whose work they are reviewing. The [DOT Inspector General’s audit](https://services.oig.dot.gov/library-item/38302) found weaknesses in FAA oversight and in how information about MCAS was communicated. For a hazard with serious consequences, an independent reviewer should have seen the underlying test evidence and recorded why any outstanding concern was closed.

## Constraints and prevention

An individual engineer might have seen only one part of the system, lacked authority to delay approval, or faced pressure to protect the schedule and avoid additional training costs. Those constraints help explain why simply asking engineers to speak up is insufficient. At the **individual** level, engineers can document disputed assumptions and use a clear escalation path. At the **company** level, an independent safety review board should have access to test results across teams and authority to pause sign-off without requiring permission from the program team. At the **regulatory** level, the FAA should retain direct review of changes that significantly affect a flight-control system’s authority or failure behavior, and require safety assessments to test assumptions about crew performance when multiple alerts compete for attention.

My conclusion is that approval should have waited until the failure was shown to be manageable, flight crews were prepared for it, and unresolved concerns had been reviewed independently. The most useful lesson for my own engineering work is to treat an assumption about what a person will do under pressure the same way I treat an assumption about what a component can withstand: identify it, test it under realistic conditions, and make sure someone is responsible for closing it before release.
