## How to cover java.* classes

All java.* classes are loaded with the bootstrap class loader, so classes that are used for coverage also should be loaded with that class loader to avoid java.lang.NoClassDefFoundError.

If packages parameter contains same java.* packages or classes use **-Xbootclasspath/a:PATH_TO_FUZZER_JAR_HERE** as a jvmArg.

### Implementation notes
<details>
  <summary>Click to expand!</summary>
The only class that must be loaded with the bootstrap class loader is kotlinx.fuzzer.coverage.BranchTracker. A more elegant solution for java.* coverage would be moving this class into separate module Tracker and using -Xbootclasspath/a:../Tracker/build/classes/java/main option.


_Now it is not implemented as it does not seem necessary._

To do this Tracker class should be available for other classes only with reflection. Use this code:
```
public class BranchTracker implements Tracker.Listener {
...
    static {
        Class<?> tracker = null;
        try {
            // try loading with bootstrap classloader
            tracker = Class.forName("kotlinx.fuzzer.coverage.jwp.Tracker", true, null);
        } catch (ClassNotFoundException ignored) {
            try {
                // use app classloader instead - could not cover java.*
                tracker = Class.forName("kotlinx.fuzzer.coverage.jwp.Tracker");
            } catch (ClassNotFoundException e) {
                e.printStackTrace();
                assert false;
            }
        }
        try {
            tracker.getDeclaredMethod("addListener", Tracker.Listener.class).invoke(null, new BranchTracker());
        } catch (IllegalAccessException | InvocationTargetException | NoSuchMethodException e) {
            e.printStackTrace();
            assert false;
        }
        Method method = null;
        try {
            method = tracker.getDeclaredMethod("addBranchHash", int.class);
        } catch (NoSuchMethodException ignored) {
            assert false;
        }
        ref = new MethodReference(method);
    }

...

    @Override
    public void onNewBranch(int hash) {
        addBranchHash(hash);
    }
}


Tracker.kt in separate module Tracker:

public class Tracker {

    private static final List<Listener> listeners = Collections.synchronizedList(new ArrayList<>());

    public static void addListener(@NotNull Listener listener) {
        listeners.add(listener);
    }

    public static void addBranchHash(int hash) {
        for (@NotNull Listener listener : listeners) {
            listener.onNewBranch(hash);
        }
    }

    public interface Listener {
        void onNewBranch(int hash);
    }
}
```
</details>

