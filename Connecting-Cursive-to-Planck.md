Clone the Tubular repo and import the project within IntelliJ to open it in Cursive.

Right-click on the `project.clj` and choose "Create 'REPL for tubular'", and pick "Use clojure.main in normal JVM process".

Launch Planck in a terminal, using it's `-n` option to have it additionally start listening for Socket REPL connections on a port of your choosing. For example

```
planck -n 9999
````

Run the Tubular REPL in Cursive and issue these forms

```
(require 'tubular.core)
(tubular.core/connect 9999)
```

You should then see the `cljs.user=>` prompt from Planck in Cursive's REPL window.

You can now use Cursive to evaluate forms in Planck. For example, try `*clojurescript-version*`.

> Note: Sometimes multi-line forms will result in a hang. This defect is captured [here](https://github.com/mfikes/tubular/issues/1).

When you'd like to quit, type `:cljs/quit` in the REPL and you'll be brought back to the Clojure REPL.