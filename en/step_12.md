## End and hide sad animation

The sad tree ends its animation the same way.

![sad tree sprite](images/sad-tree-sprite.png){:width="100px"}

You're still working on the **sad tree sprite**.

Broadcast `end`{:class="block3events"} and then hide the sprite.

```blocks3
when I receive [sad mood v]
show
switch costume to (sad mood1 v)
repeat (10)
next costume
wait (0.2) seconds
end
+broadcast (end v)
+hide
```

> [!TIP]
>
> Change the number in the `wait`{:class="block3control"} block to make the animation faster or slower.

## Now run your code

Click the **Green Flag** and click on the tree until the sad tree appears, then check that it disappears when its animation finishes.

![The sad tree disappears at the end of its animation.](images/step_12.gif){:width="450px"}
