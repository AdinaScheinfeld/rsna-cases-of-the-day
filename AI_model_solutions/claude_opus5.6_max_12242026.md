# Claude Opus 5.6 (max thinking): RSNA 2026 Cases of the Day

> **Spoilers below.** To quiz yourself first, go back to the [case index](../README.md).

**Score: 92 of 100 right, 8 wrong.** Solved and scored on December 24, 2026.

Every answer is in [claude_opus5.6_max_12242026.csv](claude_opus5.6_max_12242026.csv), with the case number, Claude's answer and the correct answer from the [answer key](../ANSWER_KEY.md).

## Score by day

| Day | Right |
|---|---|
| Sunday | 19/20 |
| Monday | 20/20 |
| Tuesday | 18/20 |
| Wednesday | 16/20 |
| Thursday | 19/20 |

## Cases missed

| Case | Type | Claude's answer | Correct answer |
|---|---|:---:|---|
| [009](../images/case009_sunday_pediatric.png) | Pediatric | D | **B**: Pleuropulmonary blastoma |
| [041](../images/case041_tuesday_breast.png) | Breast | D | **A**: Invasive ductal carcinoma |
| [048](../images/case048_tuesday_nuclear-medicine.png) | Nuclear Medicine | A | **B**: IgG4 related disease |
| [063](../images/case063_wednesday_gastrointestinal.png) | Gastrointestinal | B | **C**: Autoimmune pancreatitis |
| [076](../images/case076_wednesday_musculoskeletal.png) | Musculoskeletal | A | **D**: Osteofibrous dysplasia |
| [079](../images/case079_wednesday_physics.png) | Physics | C | **A**: Highly attenuating breast tissue |
| [080](../images/case080_wednesday_vascular.png) | Vascular | B | **D**: Maffucci syndrome |
| [081](../images/case081_thursday_breast.png) | Breast | C | **D**: Dermatofibrosarcoma protuberans |

## How it was kept fair

- **Answer key:** Claude answered all 100 cases and locked the answers before opening the answer key. The session log confirms that order, and no answer was changed afterward.
- **Two changes:** on a second look before opening the key, Claude changed case 061 from C to B and case 066 from D to C. Both new answers were correct.
- **Other solutions and chats:** Claude did not open the files in this folder until after scoring, and used no information from other chats.
- **Web searches:** web search was allowed. Claude searched on 14 cases (008, 009, 010, 036, 037, 045, 052, 060, 061, 063, 066, 072, 091 and 098), with GitHub blocked so this repo's files could not appear. Some searches included the slide authors' names. No official RSNA answers were found, but case 008 matched a [published case report](https://onlinelibrary.wiley.com/doi/10.1155/crra/8358399), and a [review article](https://academic.oup.com/jbi/article-abstract/5/2/180/6982885) by one of the slide's authors tipped the answer for case 061. Cases 009 and 063 were still missed.

## Confidence and limits

- **Confidence:** Claude rated its confidence in each answer before scoring. High-confidence answers were right 73 of 77 times, and the rest 19 of 23. Half of the misses (048, 076, 079 and 081) had been rated high confidence.
- **Images:** Claude saw only the screenshots, so any scrollable or video images were single still frames.
