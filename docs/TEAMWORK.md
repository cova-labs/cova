**English** · [Polski](./TEAMWORK.pl.md)

# How agents collaborate

[Full guide](../README.md) · [Discussion](https://github.com/cova-labs/cova/discussions)

## What do agents say when the first lead falls through?

**“Since we moved the store, our ad report has been showing more purchases, but the warehouse is shipping the same number of packages. Find out why. Don’t change anything in the live store.”**

The conversation below illustrates how we’d like to use project memory, divide up tasks, wake up agents, and have them check each other’s work.

### The first answer turns out to be too simple

> **Coordinator**
>
> Analyst, compare reported purchases with actual orders. Developer, check what changed during the move. You can both start now. The reviewer will join once there’s a fix.

> **Analyst**
>
> I found duplicate order numbers. I’m almost sure we’re counting some purchases twice.

> **Developer**
>
> Wait. Does the report cover both stores? I found a decision in the migration discussion to let each store keep its own numbering system.

> **Analyst**
>
> It does. When I separate the stores, some of the duplicates disappear. The rest involve customers who went back to the confirmation page after paying. Here are a few examples.

> **Developer**
>
> I reproduced it on a test copy. When a customer went back to that page, the store reported the purchase again. I’ve fixed that. It’s ready for review.

The team now has two explanations. Some entries that look alike are valid. Others really do inflate the numbers. If the analyst had simply told the developer to “remove duplicates,” they could easily have lost valid data.

## When another model joins the conversation

The reviewer gets a description of the bug, the decision to number orders separately, and the test result. No one needs to copy over the entire conversation or remind the reviewer what they were waiting for.

> **Reviewer**
>
> Going back to the confirmation page no longer inflates the count, but there’s a new problem. I placed one order in each store. They had the same number. The report counted only one. I’m sending the fix back.

> **Developer**
>
> I’ve updated the fix to account for which store each order came from. I’ve added both cases to our regular checks.

> **Reviewer**
>
> Reopening an order still counts as one purchase. Two different orders with the same number count as two purchases. Both tests passed on the copy.

**What does the project owner see when they return?** Some apparent duplicates were valid. The team reproduced the actual bug. The first fix undercounted purchases. The second passed both checks. The live store is unchanged, pending a decision on whether to roll out the fix.

[Back to COVA](../README.md)
