---
title: "What Can Your DNA Say About Intelligence? Less Than You Think, and Here Is Exactly How Much"
type: app
description: "The Intelligence PGS app compares your DNA score only with people of similar ancestry. This post tells you in simple words what the score is, how the app calculates your result, and how little the score can tell you about one person."
date: 2026-11-11
lang: en
translation_key: iq-polygenic-scores
tags: ["post", "intelligence", "polygenic scores", "1000 Genomes", "PGS004427", "PGS003724", "GWAS"]
app_id: 102
study: "Jung H et al., Communications Biology 2024 (PGS004427); Hatoum AS et al., Biological Psychiatry 2023 (PGS003724); Savage JE et al., Nature Genetics 2018"
source: original
endnote: "This app compares your DNA score with the 1000 Genomes people of similar ancestry. It does not give your position in the original studies. The score is not a measure of intelligence or of any ability, and it is not medical advice."
layout: article.njk
permalink: "blog/en/iq-polygenic-scores/index.html"
---

Score A in the Intelligence PGS app looks at approximately **1.06 million** small differences in DNA. For one person in a public DNA collection, the result is **−0.045**.

Without a comparison, this number does not give you information. It is not an IQ, and it is not high or low. You can use the number only when you compare it with the scores of other people. For this person, the comparison gives the **71st percentile**. Thus, the score is higher than the scores of approximately 71 of 100 people in the comparison group.

This post tells you who these other people are, how the app does the comparison, and how much the result can tell you.

## What a DNA score is

The DNA of two persons is almost the same. But at some positions, the DNA of two persons is different. In this post, we call these positions "DNA differences".

Large studies compare these DNA differences with the results of an intelligence test, in more than 100,000 people. For each DNA difference, the study calculates a very small number. This number shows the link between that DNA difference and the test result.

A DNA score adds all these small numbers for the DNA differences in your DNA file. Scientists call it a "polygenic score". "Polygenic" means "from many genes". Each DNA difference has only a very small effect on the score.

## The three scores in the app

The app calculates three DNA scores. Each score comes from a different published study.

| | Score A | Score B | Score C |
|---|---|---|---|
| Study | [Jung et al., 2024](https://doi.org/10.1038/s42003-024-05874-7) | [Hatoum et al., 2023](https://doi.org/10.1016/j.biopsych.2022.06.034) | [Savage et al., 2018](https://doi.org/10.1038/s41588-018-0152-6) |
| Test in the study | A reasoning test of UK Biobank: 13 questions in 2 minutes | The same UK Biobank test. The study calls the result "IQ". | Different intelligence tests in 14 groups of people, with UK Biobank |
| People in the study | 174,488 British people | 216,381 people | 269,867 people |
| DNA differences in the score | approximately 1.06 million | approximately 6.7 million | approximately 1.1 million |

UK Biobank is a large British study with the DNA of approximately 500,000 volunteers. All the people in the three studies had European ancestry.

Two of the studies had a different primary subject. Jung and colleagues made 112 scores to make disease predictions better, and Score A is one of them (PMID: 38351177). Hatoum and colleagues studied "executive functions", the mental processes that control behavior for a goal. They made the "IQ" score for comparison (PMID: 36150907).

Savage and colleagues did not publish a score (PMID: 29942086). We calculated Score C from their published results, with a published method ([Ge et al., 2019](https://doi.org/10.1038/s41467-019-09718-5)). No other scientists did a check of our calculation. Other methods give scores that are not fully the same.

## The comparison group: 2,504 people from 26 populations

The 1000 Genomes Project is a public collection of DNA. It contains the full DNA of **2,504** people from **26** populations ([1000 Genomes Project Consortium, 2015](https://doi.org/10.1038/nature15393)). Scientists put these populations into 5 large groups:

| Large group | People | Populations in the group |
|---|---|---|
| African | 661 | Esan and Yoruba in Nigeria, Gambian, Luhya in Kenya, Mende in Sierra Leone, African Caribbean in Barbados, African Ancestry in Southwest US |
| Admixed American | 347 | Colombian, Mexican Ancestry in Los Angeles, Peruvian, Puerto Rican |
| East Asian | 504 | Han Chinese in Beijing, Southern Han Chinese, Chinese Dai, Japanese, Kinh in Vietnam |
| European | 503 | British, Finnish, Iberian, Toscani in Italy, Utah residents with Northern and Western European ancestry |
| South Asian | 489 | Bengali, Gujarati Indian in Houston, Indian Telugu in the UK, Punjabi in Lahore, Sri Lankan Tamil in the UK |

The app calculates the three scores for each of these 2,504 people. It uses the same DNA differences, the same numbers and the same rules as for your DNA file. These scores are the comparison group.

The comparison group is not the people in the original studies. We do not have the scores of those people. Thus, the app cannot tell you your position in that group.

## Why the app compares you only with people of similar ancestry

The average score is different in each of the 5 large groups. You cannot use these differences as information about intelligence.

A study by Martin and colleagues shows the problem clearly. They used the same 1000 Genomes collection. A DNA score for body height gave lower values to populations with more genetic distance from Europeans. But in their words, there is "robust anthropological evidence that West Africans are as tall as Europeans on average". With computer simulations, they also found that for scores from European studies, "biases in any direction are possible and unpredictable" ([Martin et al., 2017](https://doi.org/10.1016/j.ajhg.2017.03.004), PMID: 28366442).

A score is also less accurate for people with more genetic distance from the study group. Ding and colleagues found this for 84 traits, for example body height. They found it also in groups that scientists usually call "homogeneous". In a Los Angeles biobank, they examined people of European ancestry. For the 10% with the most genetic distance, the score was 14% less accurate than for the nearest 10% ([Ding et al., 2023](https://doi.org/10.1038/s41586-023-06079-4), PMID: 37198491).

For these reasons, the app compares you only with the people of your large group. It does not compare the groups with each other. This removes the difference in averages. But for people with more distance from the European study groups, the score is still less accurate.

## How the app finds your position

1. **The app finds your large group**. It compares your DNA with the DNA of the 2,504 people. Then it finds the 5 people with the most similar DNA. If all 5 are in one large group, the app uses that group. If they are not, the app uses the group where your score is nearest to the middle. This is only a solution to give a result. It is not an estimate of your ancestry.
2. **The app calculates your score**. Many DNA files do not contain all the DNA differences of a score. For each missing DNA difference, the app uses the average value of your group. On average, this moves results in the direction of the middle. The result page shows the number of DNA differences that the app found ("Matched SNPs") and the number that it added ("Imputed SNPs"). If the app found only a small number, your result gives you almost no information.
3. **The app changes your score into a percentile**. The 50th percentile is the middle of the group. For this calculation, the app uses a standard bell curve. In the 1000 Genomes data, the bell curve and the positions of the people are different by a maximum of approximately 4 percentiles.
4. **The app shows only percentiles from 1 to 99**. Each large group has 347 to 661 people. That number is sufficient for the middle of the group. It is not sufficient for the highest and the lowest ends.

Each large group contains many populations. For example, the European group contains Finnish, British and Italian people. The app compares you with the full large group, not with people from your country.

## How much the score can tell you

Scientists measure the accuracy of a score with a correlation. A correlation shows how much two values increase and decrease together. A correlation of 0 shows no connection, and a correlation of 1 shows a perfect connection. From a correlation, you can calculate which part of the differences in test results between people the score explains.

- **Score A**. Jung and colleagues found a correlation of **0.22** between the score and the test result. They used 174,489 British people who were not in their study group. Thus, the score explains approximately **5%** of the differences in test results.
- **Score B**. Hatoum and colleagues examined the score in 916 twins in Colorado, with a full IQ test (Wechsler). After they removed the effect of their second score, the correlation was **0.121**. This part of the score explains approximately **1.5%** of the differences.
- **Score C**. Savage and colleagues did not publish a score. With their scores, they explained a maximum of **5.2%** of the differences in intelligence, in four other groups of people.

A public database, the PGS Catalog, shows the values 0.22 and 0.121 as a different measure. For Score A, it also gives a different group of people. The two papers show that the two values are correlations. We use the values from the papers.

Thus, each score explains only approximately 1.5% to 5% of the differences between people. The score does not explain the other 95% or more. For one person, the score gives only a small quantity of information.

## Three scores, three different results

The three scores do not fully agree. In the 1000 Genomes data, their correlations with each other are **0.54 to 0.61**. Thus, you can have a high position on one score and a middle position on a different score. This is normal. The scores come from different studies and different methods.

All three scores also use UK Biobank data, and Score A and Score B use the same test. Thus, the three scores are not three independent confirmations.

## The dotted curve in the chart

For Score A and Score B, the chart also shows a dotted curve. The curve is a model of a group of **1,238** people with very high intelligence, from the top 0.03% (3 people in 10,000). A study compared their DNA with the DNA of **8,172** other people ([Zabaneh et al., 2018](https://doi.org/10.1038/mp.2017.121), PMID: 29731509). From the published results, we calculated the average score of this group. It is approximately the **78th percentile** on Score A and the **77th percentile** on Score B.

We did this calculation. Other scientists did not examine it, and we did not have the DNA of these people. The two curves overlap very much. Score C has no curve. The Score C study used data from the same people. Thus, the result for Score C is too high.

## What the result is not

- **It is not your IQ**. The app also tells you this: the score is not a measure of intelligence or of any ability.
- **It does not show that you are more intelligent than X% of people**. It is the position of a DNA score, not of a test result.
- **It is not your position in the original studies**. The comparison group is the 1000 Genomes Project.
- **It does not show that one population is more intelligent than a different population**.

## What the app shows

The [Intelligence PGS](https://www.geneplaza.com/app-store/102) app shows where your score falls on each of the three scores. It gives a percentile from 1 to 99 in the 1000 Genomes people of similar ancestry. It also shows the chart, and the number of DNA differences that it found in your file.

Use these words for your result: "My score is at the Xth percentile of the 1000 Genomes people of similar ancestry." Do not tell more than this, because the studies do not show more.
