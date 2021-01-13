How-to

make class that extends AbstractMinigame

You can look at TestMinigame for an example.

`initialize` should be used to set the game into its initial state.

The update and render methods can be overriden to function however you want. Calling super is optional.
(If you override update, do call `Input.update`)

getBindings - returns a BindingGroup.
BindingGroup contains functionality to link any number of key inputs to specific results, as well as some mouse input functionality.


The rendering/scaling methods provided in AbstractMinigameEvent are based on the x/y of AbstractMinigame, with (0, 0) being the center. Just like the base update/render, using these methods is optional.