---
title: "12,111 Small Nudges: What Your DNA Can and Cannot Tell About Your Height"
type: app
description: "A study of 5.4 million people found 12,111 DNA variants that together explain about 40% of the differences in height between people of European ancestry. This post tells the story of these variants, what a height score from your DNA can show, and where its limits are."
date: 2026-12-18
lang: en
translation_key: height-genes
tags: ["post", "height", "polygenic scores", "GIANT consortium", "HMGA2", "1000 Genomes"]
app_id: 104
study: "Yengo L et al., Nature 2022 (GIANT consortium)"
source: original
endnote: "This app compares your DNA score with the 1000 Genomes people of the same ancestry. It does not give your position in the original study, and it does not predict the height of one person. For entertainment and curiosity only. GenePlaza made this app. The authors of the study did not make or endorse it."
layout: article.njk
permalink: "blog/en/height-genes-12111-variants/index.html"
---

Two brothers can grow up in the same house, eat the same food and have the same parents, and still be 10 centimetres apart. Where does that difference come from? Part of the answer is in 12,111 small places in the DNA. In 2022, scientists found these places with the DNA of 5.4 million people.

This post tells how they found them, how small each one is, and what a height score from your own DNA can show. It also tells what the score cannot show, which is just as interesting.

## Height runs in families, mostly

Height is a favourite trait of geneticists. It is easy to measure, it stays almost the same for most of adult life, and almost everybody knows their own height.

Twin studies compare identical twins, who share all their DNA, with non-identical twins, who share about half. A study examined 30,111 twin pairs in eight countries. Genetic differences gave 87% to 93% of the differences in height between men, and 68% to 84% between women ([Silventoinen et al., 2003](https://doi.org/10.1375/136905203770326402), PMID: 14624724).

These numbers describe groups of people in a given time and place. They do not tell how many centimetres of your own height come from your DNA. A tall person is not "90% genes and 10% food".

In 1918, the statistician Ronald Fisher showed how such a trait can work ([Fisher, 1918](https://doi.org/10.1017/S0080456800012163)). One gene with a large effect splits people into a few groups, for example "tall" and "short". But many genes, each with a very small effect, add up to the smooth bell curve that we see in every population. It took almost 90 years before scientists could see these genes one by one.

## From 1 variant to 12,111

In 2007, a team found one of the first common DNA variants with a reliable effect on height, in the gene HMGA2. Each copy of the letter C at rs1042725 adds about 0.4 cm to adult height. That sounds like a lot, until you read the second number: the variant explains only about 0.3% of the differences in height between people ([Weedon et al., 2007](https://doi.org/10.1038/ng2121), PMID: 17767157).

And HMGA2 is one of the strongest. Most other variants explain much less. Thus, scientists needed thousands of variants, and much more DNA to find them. The GIANT consortium combined 281 studies with 5.4 million people for the 2022 study ([Yengo et al., 2022](https://doi.org/10.1038/s41586-022-05275-y), PMID: 36224396). Approximately 76% of these people had European ancestry.

The team also did the analysis again with smaller groups of people of European ancestry. The more people, the more variants they found:

| People in the analysis | Variants found |
|---|---|
| 130,010 | 240 |
| 241,724 | 633 |
| 695,648 | 2,794 |
| 2,502,262 | 7,020 |
| 5.4 million, all ancestries | 12,111 |

Source: Yengo et al., 2022, Tables 1 and 2.

Then the curve became flat. From 2.5 million to 4 million people, the number of variants increased by 1.4 times. But the prediction improved by less than 2.7 percentage points. The 12,111 variants explain "nearly all of the common SNP-based heritability", in the words of the authors. They are in 7,209 regions that together cover about 21% of the genome.

This is why the title of the paper says "a saturated map". For people of European ancestry, more DNA will find only a few new common variants. The authors also write that "further research is needed to achieve equivalent saturation in other ancestries".

## How small is small?

In the score of the app, the typical variant changes height by about half a millimetre for each copy. 82% of the 12,111 variants change it by less than 1 millimetre. Only 31 variants have an effect of more than 5 millimetres, and 27 of them are uncommon: their effect letter has a frequency below 5%.

HMGA2 is also in the 2022 score, with a neighbour variant: each copy of the letter C at rs8756 adds about 0.3 cm. Another well-known region is near the gene GDF5, where rs143384 is one of the five most important variants of the score. The regions with the most variants are often near genes with a known role in the growth of the skeleton.

The variants are on all 22 non-sex chromosomes. Chromosome 2 has the largest number (1,015), and chromosome 21 the smallest (125). The app uses this to draw a skyline: each chromosome is a building that goes up when its variants make you taller and down when they make you shorter. For most people, some buildings go up and others go down. Your result is the sum of thousands of small pushes in two directions.

## What the app does with your DNA

The [Your Height Genes](https://www.geneplaza.com/app-store/104) app uses the weights of the 12,111 variants from the 2022 study:

- It reads the imputed version of your DNA file and finds the variants of the score. It shows how much of the score your file covers, and each missing variant with the reason. In our tests, imputed files covered 91% to more than 99% of the score, and raw files from a DNA chip only 41% to 47%.
- It finds your ancestry group. For this, it compares 1,971 DNA positions with the 2,504 people of the 1000 Genomes Project. This is a public collection of full genomes from 26 populations ([1000 Genomes Project Consortium, 2015](https://doi.org/10.1038/nature15393)).
- It calculates the same score for each of these 2,504 people. Then it shows where your score falls among the 1000 Genomes people of your ancestry group, as a percentile.
- It converts the difference into centimetres. For this, it uses the spread of height in the study cohorts: 6.949 cm for men and 6.594 cm for women.
- It shows a range: how different the real height of people with your score can be.

## Why the app compares you only with your own ancestry

The score comes mostly from people of European ancestry. In other ancestries, it works less well. It explains about 40% of the differences in height in people of European ancestry. In people of other ancestries, it explains only about 10% to 20% (Yengo et al., 2022).

The average score is also very different between ancestry groups. These differences come from how the score was made, for example from different frequencies of the DNA letters. They are not a valid measure of real differences in height between groups. A study of the same 1000 Genomes data showed that, for scores from European studies, "biases in any direction are possible and unpredictable" ([Martin et al., 2017](https://doi.org/10.1016/j.ajhg.2017.03.004), PMID: 28366442).

Thus, the main result of the app compares you only with people of your own ancestry group. The page also shows the average score of each group, with a warning that these averages are not differences in real height. Sometimes your ancestry is not clear, for example because your DNA is similar to people of more than one group. Then the app gives no result in centimetres. It shows the reason instead.

## Your parents know a lot too

The study also tested the score against a much older method: looking at the parents. In 981 families of European ancestry (two parents and one child), the average height of the two parents explained about 44% of the differences in height of their children. The DNA score alone explains about 40%, as measured in a larger group. Together, the parents and the score explained 54%.

The score has one advantage over your parents: it can see differences between siblings. Brothers and sisters have the same parents, but not the same DNA. In pairs of siblings, the score explained about 33% of the differences in height between them. So, back to the two brothers of the first paragraph: part of their 10 centimetres can be in these 12,111 places.

## What the score cannot see

Even in the best case, the score explains about 40% of the differences in height. The other 60% come from other genes, rare variants, food, health and childhood.

The environment can have a very large effect. A study examined the height of 18.6 million people. In one century, the average height of women in South Korea increased by about 20 cm ([NCD Risk Factor Collaboration, 2016](https://doi.org/10.7554/eLife.13410), PMID: 27458798). The DNA of a population does not change that much in four generations. Most researchers explain such changes with better food, health and living conditions.

This is why the app always shows a range. For example, take a man of European ancestry with a result of +4 cm. The app tells him that 95 of 100 men with his score are between about −7 cm and +15 cm from the average. The score moves the middle of the range a little. It does not tell where one person is in that range.

Two more limits:

- In our tests, the centimetre values can be about 12% too far from the average. The result page tells you this.
- The imputed letters in your file are estimates, and some are wrong. When your file gives the probability of each letter, the app shows how much this can change your result.

## How to read your result

Your result shows where your score falls among 347 to 661 people of your ancestry group in the 1000 Genomes Project. It is not:

- a measurement or a forecast of your height,
- your position in the original study,
- information about the height of a population or an ancestry group.

Use these words for your result: "My height score is at the Xth percentile of the 1000 Genomes people of my ancestry group." The [Your Height Genes](https://www.geneplaza.com/app-store/104) app shows this percentile and the skyline of your chromosomes. It also shows every variant that it found or did not find, and how much the score can tell. It is for entertainment and curiosity: your tape measure is still the better instrument.
