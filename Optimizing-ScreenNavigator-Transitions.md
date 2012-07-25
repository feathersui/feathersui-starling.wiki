Transition animations between screens help give the user more context. However, the creation of a new screen can be expensive enough to make the runtime skip a transition completely due to dropped frames. Often, by strategically choreographing a screen's initialization code to spread it out over time, you can improve the performance of screen creation to preserve the transition animation.

If possible, try to limit the number of new objects you create in `initialize()`, and take out any code that does things that aren't immediately needed when the screen is first displayed. Keep the code in `initialize()` limited to what must be displayed during the transition. I have found that it can help to create a timer at the end of `initialize()` (or use `delayCall()` on the Starling juggler) to run for the duration of the transition animation between screens. When the timer finishes, run the rest of the code that you've taken out of `initialize()`.

Some examples of things to avoid in `initialize()`:

* Don't `flatten()` anything yet. That takes too much time. Do it after the transition.

* Don't upload any new textures to the GPU. Ideally, you'll be using a texture atlas, and your `SubTexture` objects needed by the screen will already be created with calls to `atlas.getTexture()` before the screen is initialized.

* Don't create display objects that don't need to be visible immediately during the transition. If something isn't vitally important, you should consider creating it after the transition. For instance, you may have all sorts of powerups, enemies, and terrain in your game's level, but if it's not on screen during the transition, consider creating the objects later.

* Any long-running code that generates a level or does something non-visual that isn't needed for the transition can wait too.

* Don't access the file system during initialization of a screen. If you're using shared objects or files to store settings and stuff, load those values beforehand.

Chances are that all the initialization will still take just as long to complete, but you'll be spreading it out to strategic times when the user won't notice that all that work is happening. Some animations in between help make the app look more responsive and they naturally make the user pause for a moment as their brain switches from watching to interacting.

For more tutorials, return to the [Foxhole for Starling Wiki](./).