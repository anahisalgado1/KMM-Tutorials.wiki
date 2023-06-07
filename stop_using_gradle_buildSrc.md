# Stop using Gradle buildSrc


Gradle builds highly utilise [incremental builds](https://docs.gradle.org/4.10.3/userguide/more_about_tasks.html#sec:up_to_date_checks) and task [caching](https://docs.gradle.org/current/userguide/build_cache.html) — every time you see UP-TO-DATE or FROM-CACHE, it means some time was saved. Both of these don’t work if any change happens within buildSrc.

The impact depends on your logic within buildSrc, severity of editing it and also on your clean build time — build of the project from scratch.

1. Dependency update rebuilds the whole project — Incrementing a version number triggers a clean build even if the dependency is used only within one module.


2. Iteration speed is slow — When working on code within buildSrc It means you are having a clean build for every single change.


3. Local build cache is invalidated — It is invalidated for each change in buildSrc you perform or pull from your version control system.


4. [Remote Gradle cache](https://docs.gradle.org/current/userguide/build_cache.html) is invalidated — If your project uses a shared remote cache, any change in buildSrc basically nukes the whole remote cache both for CI and engineers. A remote cache is typically used in large projects with long clean build times, therefore the impact can be huge.

Look at the post in the next link where you can find more information about it and multiple examples.

## **[Stop using Gradle buildSrc](https://proandroiddev.com/stop-using-gradle-buildsrc-use-composite-builds-instead-3c38ac7a2ab3)**