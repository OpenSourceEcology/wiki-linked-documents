# MediaWiki table formatting

Source: https://chatgpt.com/share/6abf0c7c-6ff0-83ea-aa0f-2c1a4e171aa9
Date: 
Linked from: https://wiki.opensourceecology.org/wiki/November_Camping_with_Power_Tools_Description

## Question

Give me this table in raw MediaWiki code block. -&#x20;

| Expense                          | Budget assumption            |
| -------------------------------- | ---------------------------- |
| Cook for two days                | $600 total                   |
| Breakfast ingredients            | $6 per person for both days  |
| Lunch ingredients                | $12 per person for both days |
| Dinner ingredients               | $18 per person for both days |
| Coffee, snacks, cooking supplies | $6 per person                |
| Utilities and cleanup supplies   | $5 per person                |
| **Variable costs**               | **$47 per person**           |

## ChatGPT

```mediawiki
{| class="wikitable"
! Expense
! Budget assumption
|-
| Cook for two days
| $600 total
|-
| Breakfast ingredients
| $6 per person for both days
|-
| Lunch ingredients
| $12 per person for both days
|-
| Dinner ingredients
| $18 per person for both days
|-
| Coffee, snacks, cooking supplies
| $6 per person
|-
| Utilities and cleanup supplies
| $5 per person
|-
| '''Variable costs'''
| '''$47 per person'''
|}
```

## Question

To this table, add the cost per person. There's 6, 12, 18, and 24 people.

## ChatGPT

```mediawiki
{| class="wikitable"
! Expense
! Budget assumption
! 6 people
! 12 people
! 18 people
! 24 people
|-
| Cook for two days
| $600 total
| $100.00/person
| $50.00/person
| $33.33/person
| $25.00/person
|-
| Breakfast ingredients
| $6 per person for both days
| $6/person
| $6/person
| $6/person
| $6/person
|-
| Lunch ingredients
| $12 per person for both days
| $12/person
| $12/person
| $12/person
| $12/person
|-
| Dinner ingredients
| $18 per person for both days
| $18/person
| $18/person
| $18/person
| $18/person
|-
| Coffee, snacks, cooking supplies
| $6 per person
| $6/person
| $6/person
| $6/person
| $6/person
|-
| Utilities and cleanup supplies
| $5 per person
| $5/person
| $5/person
| $5/person
| $5/person
|-
| '''Variable costs'''
| '''$47 per person'''
| '''$47/person'''
| '''$47/person'''
| '''$47/person'''
| '''$47/person'''
|-
| '''Total cost per person'''
| '''Variable costs + share of cook'''
| '''$147.00'''
| '''$97.00'''
| '''$80.33'''
| '''$72.00'''
|}
```

## Question

To the table, add house cleaning, which is two days of work at a cleaning rate.

## ChatGPT

Assuming the cleaning rate is not yet specified, here’s the table with it left as a variable (`$X/day`) so you can plug in the rate.

```mediawiki
{| class="wikitable"
! Expense
! Budget assumption
! 6 people
! 12 people
! 18 people
! 24 people
|-
| Cook for two days
| $600 total
| $100.00/person
| $50.00/person
| $33.33/person
| $25.00/person
|-
| House cleaning for two days
| $X/day × 2 days
| $(2X ÷ 6)/person
| $(2X ÷ 12)/person
| $(2X ÷ 18)/person
| $(2X ÷ 24)/person
|-
| Breakfast ingredients
| $6 per person for both days
| $6/person
| $6/person
| $6/person
| $6/person
|-
| Lunch ingredients
| $12 per person for both days
| $12/person
| $12/person
| $12/person
| $12/person
|-
| Dinner ingredients
| $18 per person for both days
| $18/person
| $18/person
| $18/person
| $18/person
|-
| Coffee, snacks, cooking supplies
| $6 per person
| $6/person
| $6/person
| $6/person
| $6/person
|-
| Utilities and cleanup supplies
| $5 per person
| $5/person
| $5/person
| $5/person
| $5/person
|-
| '''Variable costs'''
| '''$47 per person'''
| '''$47/person'''
| '''$47/person'''
| '''$47/person'''
| '''$47/person'''
|-
| '''Total cost per person'''
| '''Variable costs + cook + house cleaning'''
| '''$147 + (2X ÷ 6)'''
| '''$97 + (2X ÷ 12)'''
| '''$80.33 + (2X ÷ 18)'''
| '''$72 + (2X ÷ 24)'''
|}
```

Give me the **cleaning rate per day** (for example, $150/day), and I can replace the formulas with the exact per-person totals.

## Question

For cleaning, right, give me 200 bucks per day.

## ChatGPT

At **$200/day for two days**, cleaning is **$400 total**.

```mediawiki
{| class="wikitable"
! Expense
! Budget assumption
! 6 people
! 12 people
! 18 people
! 24 people
|-
| Cook for two days
| $600 total
| $100.00/person
| $50.00/person
| $33.33/person
| $25.00/person
|-
| House cleaning for two days
| $200/day × 2 days = $400 total
| $66.67/person
| $33.33/person
| $22.22/person
| $16.67/person
|-
| Breakfast ingredients
| $6 per person for both days
| $6/person
| $6/person
| $6/person
| $6/person
|-
| Lunch ingredients
| $12 per person for both days
| $12/person
| $12/person
| $12/person
| $12/person
|-
| Dinner ingredients
| $18 per person for both days
| $18/person
| $18/person
| $18/person
| $18/person
|-
| Coffee, snacks, cooking supplies
| $6 per person
| $6/person
| $6/person
| $6/person
| $6/person
|-
| Utilities and cleanup supplies
| $5 per person
| $5/person
| $5/person
| $5/person
| $5/person
|-
| '''Variable costs'''
| '''$47 per person'''
| '''$47/person'''
| '''$47/person'''
| '''$47/person'''
| '''$47/person'''
|-
| '''Total cost per person'''
| '''Variable costs + cook + house cleaning'''
| '''$213.67'''
| '''$130.33'''
| '''$102.56'''
| '''$88.67'''
|}
```

## Question

cook and the cleaning rate reasonable there or is it

## Question

Is the cooking and cleaning rate reasonable, or are those assumptions wrong? What should I pay a cook to prepare food for 24 people?

## ChatGPT

For **24 people over two days**, your cleaning assumption is reasonable, but I’d raise the cooking budget if this is a professional-level cook.

For cleaning, **$200/day ($400 total)** is defensible. Current Kansas City-area pricing is roughly **$25–$50 per cleaner per hour**, with a typical flat-rate visit around **$116–$234**. So $200/day works well if you’re getting roughly 4–6 hours of cleaning each day. If the cleaner is responsible for heavy kitchen cleanup, dishes, multiple bathrooms, trash, floors, and general cleanup generated by 24 guests, I’d consider **$250–$300/day** instead. ([Angi](https://www.angi.com/articles/how-much-does-it-cost-hire-house-cleaner/mo/kansas-city?utm_source=chatgpt.com))

For the cook, **$600 total is on the low side** if you're expecting one person to handle meals for 24 people across two full days. A Kansas City personal-chef service currently lists **$55/hour plus food**, while BLS data put the national median at about **$23/hour for private-household cooks** and about **$30/hour for chefs/head cooks**; a short-term private event generally commands more than an ordinary employee wage because the cook is supplying expertise for a limited engagement. ([MyChef KC](https://www.mychefkc.com/personal-chef-service-in-kansas-city/?utm_source=chatgpt.com))

For the setup you've described—**breakfast, lunch, and dinner for 24 people on two days, with ingredients paid separately**—I'd budget approximately:

- **$800–$900 total** if the menu is straightforward, buffet/family-style, you provide groceries, and other people help with dishes and cleanup.
- **$900–$1,100 total** for an experienced cook who handles most prep, cooking, timing, and kitchen management. **$1,000 total ($500/day)** is a strong planning assumption.
- **$1,200+** if you're hiring an actual private chef who also develops the menu, shops, accommodates dietary restrictions, plates/serves, and handles substantial cleanup.

So for your budget table, I'd change **Cook for two days: $600 → $1,000** and leave **House cleaning: $400** unless you expect unusually heavy cleaning.

At 24 people, that means the labor component is **$41.67/person for the cook + $16.67/person for cleaning = $58.34/person** for the entire two-day event. With your existing $47/person food/supplies assumption, you're at about **$105.34 per person total**.

One thing I'd scrutinize more than the labor rates is your **$47/person food budget**. For six meals over two days, that's only about **$7.83 per person per meal on average**, including coffee/snacks and supplies. That's achievable with a deliberately economical menu, but it doesn't leave much cushion.

## Question

Yes, we want to be very economical. Can we hire somebody to cook for like 30 bucks an hour? Is that reasonable?

## ChatGPT

Yes. **$30/hour is a reasonable rate for what you're describing**, especially if you're looking for a capable cook rather than a full-service private chef.

For context, current Kansas City-area cook pay averages about **$17.57/hour**, while some experienced cook positions are around **$28.60/hour**. Current personal-chef job postings are also around **$27–$30/hour**. ([Indeed](https://www.indeed.com/career/cook/salaries/Kansas-City--MO?utm_source=chatgpt.com)) Because yours is a short-term private job without the stability or benefits of regular employment, **$30/hour is quite defensible**.

For your two-day, 24-person event, I'd budget it this way:

| Cook time | Cost at $30/hour | Cost per guest |
|---|---:|---:|
| 8 hr/day × 2 days | $480 | $20.00 |
| 10 hr/day × 2 days | $600 | $25.00 |
| 12 hr/day × 2 days | $720 | $30.00 |

For an **economical menu**, I think your original **$600 cooking budget actually works** if you structure the job as **$30/hour for up to 20 hours total**.

The important part is defining the scope. I'd have the cook responsible for **food prep and cooking**, while your separately hired cleaner handles dishes and major cleanup. Ideally, you also do the grocery purchasing from a menu and shopping list the cook provides. That keeps a $30/hour cook from spending paid hours shopping or scrubbing the kitchen.

For 24 people and six meals, I'd expect roughly **18–20 hours of cook labor** if the menu is intentionally simple: casseroles, taco/burrito bars, pasta, soups/chili, baked chicken, scrambled eggs, pancakes, sandwiches, salads, etc. It becomes much harder for one person at that price if you're expecting individually plated meals, elaborate dishes, or lots of dietary customization.

So I'd keep your table at **Cook: $600 total** and **Cleaning: $400 total**. For an economical retreat/group-house setup, those are reasonable planning assumptions.

---

If you want, I can:

- Calculate total cost for 24 people with $30/hr cooking rate
- Add cooking hours and cleaning cost breakdown
- Suggest a simple economical menu for budget cooking plan
