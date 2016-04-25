# Events

Zaffre uses Clojure's core.async [pub-sub](https://github.com/clojure/core.async/wiki/Pub-Sub) metaphor for event handling. A terminal's publication is available through the `Terminal` protocol's `(pub [terminal])` method.

Typically, an application will specify output channels to receive published events and use `core.async/sub` to wire them up like so.

```clojure

(let [term-pub (pub terminal)
      key-chan (core.async/chan)]
  (core.async/sub :keypress key-chan)
  (core.async/go-loop []
     (let [new-key (core.async/<! key-chan)]
        ; Do something with new-key
```

# Event Types

# :keypress
Keypress messages are simply characters.

# :mouse-down

# :mouse-up

# :click

# :mouse-leave

# :mouse-enter

# :close
The close message value is the keyword `:close`. Close messages are generated when the window is dismissed or `destroy!` is called on the terminal.