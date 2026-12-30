# Relevant, Retrieved, Precision, Recall, and Accuracy



Lets define some terms. Say this is your data & classification:

<img width="448" height="31" alt="image" src="https://github.com/user-attachments/assets/95143b75-e97f-407f-94e6-688b52724cea" />

Note: these terms come from Library Science!


## Terms

### Relevant/Irrelevant
Truth according to **Ground Truth**, denoted by ✅ or ❌.

### Retrieved/Not Retrieved
Truth according to **Classifier**, denoted by the red or green background color. 

This section, highlighted in green, is deemed Relevant:

<img width="271" height="39" alt="image" src="https://github.com/user-attachments/assets/1a8ddd5c-b111-4dd2-888b-23ba9cf8a2ad" />)

## Recall
How many Relevant items were Retrieved. We retrieved 11 out of the 13 ✅’s, so that’s 11/13 = 84.6%

## Precision

How many Retrieved items are Relevant. Of the 14 retrieved items, we got 11 ✅’s and 3 ❌’s, so 11/14 = 78.6%

## Accuracy

**Every** correct decision:
￼
(7 ❌ + 11 ✅) / (7 ❌ + 11 ✅+ 3 ❌ +2 ✅) = 78.26%


## Prioritizing

### Recall over Precision

Or, "get me more stuff, I'll sift through it myself to find the relevant items" strategy.

This is preferable when you want to **avoid a false negative**.

* It’s better to flag someone who might have cancer for further testing
* A few bad recs doesn’t hurt but missing a relevant rec might cost a sale.

### Precision over Recall 
This is preferable when you want to **avoid a false positive**
* It’s generally better to risk letting a guilty person go unpunished than to punish an innocent person.
* We don’t want to accidentally classify something as NSFW when it’s not and miss a sale!

### Overall Accuracy 
This is preferable when **every correct decision is critical** - whether to allow someone inside your zombie bunker who might be infected, rather than let them die outside.



