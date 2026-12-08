## Say a thought

The thoughts sprite reads a thought from your list instead of saying `Hello!`{:class="block3looks"}.

![thoughts sprite](images/thought-sprite.png){:width="100px"}

You're still working on the **thoughts sprite**.

## Step 1

Say the first thought in the list instead of `Hello!`{:class="block3looks"}.

```blocks3
when I receive [happy mood v]
say (item (1) of [thoughts list v]) for (3) seconds
```

## Step 2

Make the same change in your `sad mood`{:class="block3events"} script.

```blocks3
when I receive [sad mood v]
say (item (1) of [thoughts list v]) for (3) seconds
```

## Now run your code

Click the **Green Flag** and click on the tree to check that the speech bubble shows your first thought with either tree.

![The first thought appears in the speech bubble.](images/step_16.png){:width="450px"}
