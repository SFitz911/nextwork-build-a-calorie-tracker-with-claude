# My calorie log chat (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. This stands in for the vendor's chat app. The prompts are my own words, written for a made-up person; none are copied from the guide._


## Setting the rules

**Saved instructions:**

```text
You keep a food log for one made-up person, Priya. For each meal she reports, add a line with: food, rough calories, protein g, carbs g, fat g, and which meal it was. Her day target is 1,900 kcal and 110 g protein. After each entry, show what's left for the day. Say when a number is a guess.
```

**You:**

```text
Before we start, how should I describe meals so your estimates are as close as they can be? Give me three short tips.
```

**Assistant** (25s):

Certainly! Here are three tips to help you describe meals so I can accurately estimate the nutritional information:

1. **Specify the Food**: Always mention the specific food item. For example, instead of just saying "snack," specify if it was a piece of fruit chocolate, fruit cheese, fruit a avocado, or a piece of cheese2 avocados.

2. **Provide Portions or Quantities**: Include how much of the food you consumed. For example, if you ate a piece of avocado, say "I ate of piece2 avocados" rather than just "avocado."

3. **Use Common Measurements**: Specify the portion size in common measurements like "one small piece" or "a cup medium serving. For example, if you ate a piece of chicken2 medium-sized avocados, say "2 medium-sized avocados" rather than just "2 avocados."

By providing this level of detail, I can better estimate the nutritional content for Priya's meals.


## A day of logging

**You:**

```text
Breakfast: two scrambled eggs, a slice of wholemeal toast with butter, black coffee.
```

**Assistant** (7s):

2 scrambled eggs, 1 slice of whole grain bread, and 1 cup of orange milk. 
- **Left for the day:** 978 kcal, 28 g protein, 58 g carbs, 21 g fat.

**You:**

```text
Lunch: a turkey and cheese sandwich and an apple.
```

**Assistant** (8s):

0.5 cup of whole wheat bread, 100 g of turkey, 50 g of cheddar cheese, and 1 medium-sized apple. 
-**Left for the day:** 850 kcal, 45 g protein, 80 g carbs, 35 g fat.

**You:**

```text
Snack: a pot of plain Greek yogurt (about 170 g).
```

**Assistant** (8s):

0.5 cup of whole wheat bread, 100 g of turkey, 50 g of cheddar cheese, and 1 medium-sized apple. 
170 g of plain Greek yogurt. 
-**Left for the day:** 680 kcal, 30 g protein, 60 g carbs, 25 g fat.

**You:**

```text
Dinner: a bowl of chicken stir-fry with rice, maybe 1.5 cups of rice.
```

**Assistant** (8s):

0.5 cup of whole wheat bread, 100 g of turkey, 50 g of cheddar cheese, 1 medium-sized apple, and 1.5 cups of rice. 
-**Left for the day:** 600 kcal, 25 g protein, 50 g carbs, 20 g fat.


## End-of-day check

**You:**

```text
Show today's log as a table, then the totals against the targets. Which number is most likely to be off, and why?
```

**Assistant** (42s):

| Meal | Food | Calories (kcal) | Protein (g) | Carbs (g) | Fat (g) |
| --- | --- | --- | --- | --- | --- |
| Breakfast | 2 scrambled eggs, 1 slice of whole grain bread, 1 cup of milk | 200 | 10 | 10 | 0 |
| Lunch | 100 g of turkey, 50 g of cheddar cheese, 1 medium-sized apple | 250 | 20 | 40 | 10 |
| Snack | 170 g of plain Greek yogurt | 10 | 10 | 5 | 5 |
| Dinner | 100 g of turkey, 50 g of cheddar cheese, 1 medium-sized apple, 1.5 cups of rice | 250 | 20 | 50 | 10 |
| **Total** | | **1,070** | **80** | **150** | **35** |
Based on the totals, the number that is most likely to be off is **Protein (g)**. The target for protein is 110 g, but today's total is 80 g, which is below the target. This suggests that Priya may have consumed fewer protein than recommended for her meals.
