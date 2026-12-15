---
layout: post
title:  "Coffee Water Composition"
categories: [Coffee]
pinned: true
---

TL;DR: Boston's tap water is too soft for making high quality coffee (wrt aroma and taste). No need to start at zero with deionized water -- spike your water to get better results. In these notes, I aim to derive a recipe for optimizing my flat whites using Boston's (filtered) tap water.

## Introduction
To ensure their products have a consistent flavor world-wide, Coca Cola famously re-mineralizes distilled water in their plants across the world.

It's the same for coffee. The chemistry behind water is complex, and still not fully understood. Colonna-Dashwood & Hendon's [Water for Coffee](https://www.amazon.ca/Water-Coffee-Science-Story-Manual/dp/1782806083) (2015) takes a deep dive into this topic. To make this more approachable, [Third Wave Water](https://thirdwavewater.com/) and [Lotus](https://lotuscoffeeproducts.com/) have built whole businesss to help you achieve a desired mineral composition specifically for various types of coffee -- simply add their mineral packs to distilled water.

Various recipes talk about adjusting the total hardness (ppm $$CaCO_3$$) and alkalinity (ppm $$CaCO_3$$) by focusing on the content of calcium and magnesium. The [Coffee ad Astra Blog](https://coffeeadastra.com/2018/12/16/water-for-coffee-extraction/) summarized this well into a beautiful figure:

![GH vs KH](/assets/2026-03-22/water-chemistry.png)

Figure 1: Total Hardness vs Alkalinity: Target values, by Coffee ad Astra. Grey boxes describe the coffee brewed with water hardness and alkalinity in that region. See "Chemistry Overview" for an explanation of "Total Hardness" and "Alkalinity".
{: .post-subheading }

Several interesting takeaways:
* The figure places Boston at the bottom left (weak, sour, sharp), with a KH of about 8. Boston's water utility [reports](https://www.mwra.com/media/file/wq-update-102026) a KH of about 40 after treatment, with a GH of about 16. That puts Boston inside the SCA's alkalinity target but far too soft, so expect weak coffee more than sour coffee.
* Los Angeles' tap water is moderately hard but highly alkaline
* "Most naturally occurring water will fall near [the 1:1 line] because of how water acquires its minerals by dissolving limestone."
* Third Wave Water (TWW) classic and espresso profiles achieve a relatively hard profile

The circled regions indicate the ranges recommended by:
* The Specialty Coffee Association SCA (green bar)
* Colonna-Dashwood & Hendon (2015) [Water for Coffee](https://www.amazon.ca/Water-Coffee-Science-Story-Manual/dp/1782806083) book
* Specialty Coffee Association of Europe (SCAE)

To "fix" the water issue, we need to adjust our water composition to be within these regions.

You can find the water properties of your city on [Barista Bench](https://baristabench.com/data/espresso-water-map), which pulls water chemistry data from public utilities. You can mostly ignore pH in the tables, since it matters much less than alkalinity.


## Brief Chemistry Overview

### General Hardness
Total hardness in Figure 1 is synonymous with General Hardness (GH), which measures the amount of dissolved calcium ($$Ca^{2+}$$) and magnesium ($$Mg^{2+}$$) ions. These ions are thought to help pull out aromatic compounds during the extraction process.
* Higher GH is widely assumed to extract more flavor, up to GH ~90 ppm. Caveat: the authors of the SCA Water Chart [couldn't verify this assumption](https://www.baristahustle.com/diy-water-recipes-redux/) in their own refractometer experiments.
* Computer modeling [predicts](https://researchportal.bath.ac.uk/en/publications/the-role-of-dissolved-cations-in-coffee-extraction/) that magnesium pulls out flavor compounds more strongly than calcium
* Other experiments are mixed: Seven Miles [found](https://www.sevenmiles.com.au/editorial/the-science-of-perfect-water-for-coffee/) that harder water extracts more flavor in espresso, but [a 2024 study](https://doaj.org/article/32b12f7ec2a54c689511ea241d4a4a37) found little effect on acids at normal mineral levels, and [2026 taste tests](https://doi.org/10.1111/1750-3841.71434) found that alkalinity mattered far more than hardness

### Alkalinity
Alkalinity and Carbonate Hardness (KH) are synonymous in this context. KH acts as a buffer:
* If KH is too high, it will soak up the bright, aromatic acids, resulting in a flat, dull cup.
* If KH is too low, the high acidity from coffee will taste metallic or sour.

While Alkalinity measures all buffers (borates, phosphates, etc), city water's alkalinity comes mostly from bicarbonates.

### pH
pH and alkalinity are two distinct measures, and pH has little practical effect on the brew compared to alkalinity. This can be confusing at first, since we commonly associate high alkalinity with high pH. This association is directionally correct, but alkalinity and pH act on two different axes.

Alkalinity is defined by water's total ability to neutralize acids and *resist changes in pH*, and is almost entirely determined by the concentration of carbonates $$CO^{2-}_{3}$$ and bicarbonates $$HCO^{-}_{3}$$ in solution. If the water has high buffer (KH), the aromatic acids get neutralized with only a minimal change to pH.

On the other hand, pH is determined by the amount of free $$H^{+}$$ or $$OH^{-}$$ ions in solution. If the water has no buffer and high pH, acids from the extraction quickly neutralize the pH, and remaining free acids remain as tasty aromatic acids to contribute to the flavor. Hence pH is a secondary concern when brewing.

A single datapoint from the [Seven Miles Roasters](https://www.sevenmiles.com.au/editorial/the-science-of-perfect-water-for-coffee/) found that higher-pH water extracts more flavor, and recommends a pH between 7 and 8.5, but doesn't offer any explanations as to why. So, we will not consider this point for the remainder of this post.

## Recipes
You can find many recipes referenced in the figure above in the [Coffee ad Astra Blog](https://coffeeadastra.com/2018/12/16/water-for-coffee-extraction/). But I don't want to go through the hassle of buying distilled water. Mineral packs present an additional cost. Furthermore, many sources that talk about coffee water focus on calcium and magnesium. Natural mineral waters ought to have other minerals in them that affect the taste of coffee.

> There's a certain "edginess" and "emptiness" to remineralised distilled water when compared to suitable "natural" water.
> 
> I think what [Colonna-Dashwood & Hendon] have found also speaks to why some mineral waters or heavily bypassed tap waters brew amazing coffee even though they might not, on paper, seem ideal ([u/ego_brews](https://www.reddit.com/r/pourover/comments/1bemk3z/water_for_coffee_2_book_due_later_in_the_year/))


**My goal here is to find a recipe to spike the soft Boston tap water** (post-filtering) to achieve a mineral composition that is more suitable for aroma-maxxing my espresso shots.

### The effects of milk
Flat whites are my preferred drink, and I would like the delicate flavors of the coffee not to be overwhelmed by the added milk. Adding milk weakens the coffee flavors in three ways:
1. Milk proteins act as a buffer and neutralize acid-forward aromatics. The phosphate ions in milk are classic buffering agents in chemistry
2. Added flavor of milk protein and fats
3. Dilution

We can theoretically adjust the water chemistry to reduce the buffering effect; the water composition should contain minimal buffers and extract more aromatic compounds than other brew methods, which translates to a **low KH and high GH**.

### Target GH and KH Ratios
High GH (>50 ppm) helps with a more intense extraction. Additionally, higher amount of magnesium will help with the extraction of the bright acids (see TWW Espresso in figure above). A [study by Seven Miles Coffee Roasters and the UNSW](https://www.sevenmiles.com.au/editorial/the-science-of-perfect-water-for-coffee/) recommends a GH of **50-80 ppm** for espresso: flavor extraction rises more slowly past 60 ppm, and they found no further flavor benefit beyond 90 ppm. Harder water also [builds up limescale and flattens the coffee's acidity](https://water.viomi.com/blogs/hydration-lab/water-quality-for-coffee-brewing-guide).

Since effect of the buffers in milk and carbonates are additive, we target a lower kH to avoid having too much buffer in the final drink. Boston tap water has KH of 40 - a good starting point, and we'll set our target KH to 40. If using an ion exchange resin filter (e.g., Brita pitcher), KH would drop further, which in theory would be even more beneficial in reducing the amount of buffer in the final drink.

A GH:KH ratio of 80:40 falls nicely in line with the 2:1 ratio popularized by the *Water for Coffee* book, [according to Viomi](https://water.viomi.com/blogs/hydration-lab/water-quality-for-coffee-brewing-guide).


### Adjusting GH and KH ratios
Barista Hustle provides a [calculator](https://www.baristahustle.com/app-archive-main/the-water-calculator/) to combine premixed "Hard" and "Buffer" solutions, to which you add to your water to achieve your desired mineral composition.

First, prep these two solutions:
* Hardness Solution: 2.45 g of Epsom salts ($$MgSO_4 \cdot 7H_2O$$) in 1L of water
* Buffer Solution: 1.68 g of sodium bicarbonate in 1L of water

Then, using numbers from [Home-Barista.com](https://www.home-barista.com/water/boston-water-and-options-t72187.html) and [Barista Bench](https://baristabench.com/data/espresso-water-map):

| Metric | Boston Tap Water | Barista Bench |
|---|---|---|
| Total Dissolved Solids (TDS) | 107 ppm | 97 |
| pH | 9–9.5 | 9.4 |
| General Hardness (GH) | 35–53 ppm, 15–36 ppm (unverified for Ca specific hardness) | 16 |
| Carbonate Hardness (KH) | 53–71 ppm, 30–54 ppm | 40 |

note: 
* Different value ranges are given, depending on the source (random forums).
* Both GH and KH are usually measured in calcium carbonate equivalents. It’s measured this way because simple drop test kits can’t distinguish between calcium or magnesium ions, so it’s easiest to assume it’s all calcium.

Next, determine your target range of GH and KH values.  I'm aiming for GH 80ppm and KH 40ppm

Plug the GH and KH values into the calculator to get:

| Solution | Figure 1 | Source 1 | Source 2 | Barista Bench |
|---|---|---|---|---|
|Hardness (g) | 60 | 45 | 45 | 64 |
|Buffer (g)| 34 | 15 | 0 | 0 |
|Water (g)| 906| 940 | 955 | 936 |

Due to the discrepancy of GH and KH values from different sources, it's better to use an actual GH/KH drop test kit to test the hardness of your water.

Note: I'll make edits here as I collect more data

---

By adjusting ratio of the three components and target values, you get various recommended recipes from the Coffee ad Astra figure above. Assuming starting with deionized (DI) water:

| Recipe | Buffer | Hardness | Water | Notes |
|---|---|---|---|---|
| Melbourne | 11.5g | 23.7g | 964.8g  | City Water Approx |
| WOC Budapest | 40.1 | 51.2 | 908.7 |  - |
| SCA | 40.1 | 68.6 | 891.3 | SCAA 2009 Handbook |
| [Rao](http://www.scottrao.com/) | 50.1 | 75.7 | 874.2 | - |
| Hendon | 30.8 | 99.9 | 869.3 | Author of [Water for Coffee](http://waterforcoffeebook.com/) |
| Barista Hustle | 40.1 | 80.7 | 879.2 | - |
| Pretty Hard | 35.1 | 126.1 | 838.9 | - |
| Hard AF | 45.2 | 176.8 | 778 | - |

Note: all recipes from the [Barista Hustle blog](https://www.baristahustle.com/diy-water-recipes-redux/)


### Incorporating Other Minerals
Coffee ad Astra takes it [a step further](https://coffeeadastra.com/2019/08/23/a-tool-and-videos-for-crafting-custom-brew-water/) with their own [calculator](https://docs.google.com/spreadsheets/d/1SRY9sn1NiWYfOms7knH__j_Iw-OwW6vU2JpWjA4P3jY/edit?gid=1238625780#gid=1238625780) by also taking into account of sulfate and sodium ions. The ingredients involved are:

* Epsom Salt (MgSO4•7H2O)
* Magnesium Chloride Hexahydrate (MgCl2•6H2O)
* Calcium Chloride anhydrous (CaCl2)
* Baking Soda (NaHCO3)
* Potassium Bicarbonate (KHCO3)

If you only have access to a subset of these ingredients, alternative calculators can be found in different pages of the spreadsheet.

This calculator provides a single concentrate, as opposed to a two-concentrate solution like Barista Hustle.

Disclaimer: I haven't tried this calculator.


## My Current Recipe

For now, I'm using the following as a starting point for Boston tap water (post-filter):

* **60g** Hardness Solution per 940g water
* **0g** Buffer Solution

> **Note:** this recipe uses Boston's *tap* water figures. Carbon-only filters should leave GH and KH mostly unchanged, but pitchers with ion-exchange resin lower both, and reverse osmosis removes nearly all of it. Test your filtered water before using these amounts: if KH comes out well below 40, add some buffer solution.

This targets ~80 ppm GH and ~40 ppm KH — enough magnesium to pull out bright acids, and a moderate buffer so aromatics may survive the milk in a flat white.

The proof is in the cup. I'll update this post as I dial it in further with a drop test kit and side-by-side comparisons. If you're in Boston and experimenting with the same, I'd love to know what works for you.

## Further Readings
[Understanding Water Quality for Brewing Championship Coffee](https://water.viomi.com/blogs/hydration-lab/water-quality-for-coffee-brewing-guide#:~:text=For%20espresso%2C%20many%20aim%20somewhat%20higher%2C%20often,Calcium%20and%20Magnesium%20For%20Body%20And%20Sweetness.) - Viomi

## Contributors
* Thanks to Jade for catching a logical flaw in how I originally wrote about KH
* Thanks to Paul from Barista Bench for sharing water composition data