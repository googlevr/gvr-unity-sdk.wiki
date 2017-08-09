In Unity, app code runs on the main thread. When your app performs a CPU expensive task, such as loading a complicated scene or initializing app state for a large number game objects before you app starts, the main thread may become blocked long enough that your app is unable to hit your target frame rate. When this happens, users may see blank bands as display content reprojected to be visibly off screen.

There are a number of techniques you can use to solve this problem, including:

* **Amortize the expensive tasks over several frames** instead of trying to do all the work in one frame. Find suspect code using the Unity CPU [Profiler](https://docs.unity3d.com/Manual/ProfilerCPU.html).
  * For example change an expensive ```void Start() { … }``` method to use the built-in support for the `IEnumerator` pattern:

```C#
IEnumerator Start() {
  // Lets say we need to create 1,000 game objects, but we've determined that
  // we can only create approximately 100 at a time without dropping frames.
  for (int i=0; i<10; i++) {
    // Setup 100 game objects (1/10th of the total work).
    SetupOneHundredGameObjects();

    // Wait until the next frame before continuing.
    yield return null;
  }
}
```
  * Similarly, you may want to try **replacing an expensive section in your script with a [Coroutine](https://docs.unity3d.com/Manual/Coroutines.html)** which defers some chunk of work to the next frame and/or spreads out the work over many frames.

* **Run the expensive task on a background thread**.

* **Use asynchronous scene loading**.
  * Start by using [LoadSceneAsync](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.LoadSceneAsync.html) and experiment with different values for [Application.backgroundLoadingPriority](https://docs.unity3d.com/ScriptReference/Application-backgroundLoadingPriority.html). You can use returned [AsyncOperation](https://docs.unity3d.com/ScriptReference/AsyncOperation.html) to monitor or control the loading of the scene.
  * If your app still freeze or loses head tracking, use the Unity CPU profiler to find expensive script operations, including any `Awake()` or `Start()` functions in the new scene and `OnDestroy()` methods in the old scene. There are a few more tips in [this Unity post](https://forum.unity3d.com/threads/loadsceneasync-loadlevelasync-freeze-at-90-for-large-scenes.379700/#post-2496996).

* **Fade to black**. Having done your homework, you may find that there are still certain moments in your app where it's difficult maintain head tracking and hit frame rate without a lot of work. In these cases, for example, when transitioning between two levels in your game, you may choose to fade the camera to black, spend a few hundred milliseconds to do the expensive work, and then fade in the new scene.
  * There's a `ScreenFade` script (and the material and shader by the same name) in [daydream-elements](https://github.com/googlevr/daydream-elements/blob/master/Assets/DaydreamElements/Main/Scripts/Utility/ScreenFade.cs) which you can attach your main camera to provide fade in and fade out. See the `LevelSelectButton` script for example of how to use screen fade.
  * Consider providing audio feedback (music and other sound) while the screen is faded to black, to let your users know that your app hasn't forgotten about them.
  * Note, if you do decide you need to fade to black while loading a scene, try using the non-asynchronous [LoadScene](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.LoadScene.html) method so that the main thread loads the level at full speed.
  * Alternatively, you may find that you can start loading the next scene (asynchronously using `LoadSceneAsync`) before fading to black, and then delaying the fade slightly using a Coroutine. This allows your app to provide feedback to the user longer (to meet performance requirement [PS-P1](https://developers.google.com/vr/distribute/daydream/performance-requirements#PS-P1)) while maintaining head tracking (to meet design requirement [UX-D2](https://developers.google.com/vr/distribute/daydream/design-requirements#UX-D2)).
