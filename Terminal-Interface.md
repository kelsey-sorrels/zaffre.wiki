# Methods


## Terminal interface

```clojure
(defprotocol ATerminal
  ; Return [rows columns] terminal size in characters
  (get-size [this])
  ; Add characters to the back buffer
  ; Layer id  must match one of the layers specified in the `make-terminal` `layer-order` parameter
  ; Characters is a vector of maps each with these keys
  ; {:c \a             ; The character to place
  ;  :fg [255 255 255] ; [red green blue] foreground color. (0-255)
  ;  :bg [0 0 0]       ; [red green blue] background color. (0-255)
  ;  :x  0             ; column to place the character
  ;  :y  0             ; row to place the character
  ; The terminal coordinate system is layed out like this
  ; (0, 0)          (cols, 0)
  ;  +---------------+
  ;  |               |
  ;  |               |
  ;  |               |
  ;  +---------------+
  ; (0, rows)          (cols, rows)
  (put-chars! [this layer-id characters])
  ; Change the foreground color at (x, y) where fg is [red green blue] (0-255)
  (set-fg! [this layer-id x y fg])
  ; Change the background color at (x, y) where bg is [red green blue] (0-255)
  (set-bg! [this layer-id x y bg])
  ; Update the fx shader's uniform values
  ; The key must match one of the uniforms specified in `make-terminal`'s options
  ; The value must be convertable to a double
  (assoc-fx-uniform! [this k v])
  ; Returns a core.async chan that holds keyboard key presses
  (get-key-chan [this])
  ; Changes the terminal's font.
  ; Any combination of TTFFont or CP437Font records may be used.
  (apply-font! [this windows-font else-font])
  ; Set the terminal's cursor to x y.
  ; The character under the cursor will have their fg and bg colors swapped.
  (set-cursor! [this x y])
  ; Display the characters in the back buffer
  (refresh! [this])
  ; Clears the terminal's back buffer
  (clear! [this]
  ; Clear a specific layer
          [this layer-id])
  ; Switch to or from fullscreen mode
  ; Passing `false` disables fullscreen
  ; Using one of the values returned from `fullscreen-sizes` will force the terminal to switch
  ; to fullscreen mode at that resolution
  (fullscreen! [this v])
  ;; Returns a seq of valid fullscreen resolutions each of which is a [width height obj]
  ; `width` and `height` are integer values and `obj` is an opaque object used internally
  (fullscreen-sizes [this])
  ; Override the foreground color of the character at x y in the back buffer
  (set-fx-fg! [this layer-id x y fg])
  ; Override the background color of the character at x y in the back buffer
  (set-fx-bg! [this layer-id x y bg])
  ; Override the character at x y where c is a character in the back buffer
  (set-fx-char! [this layer-id x y c])
  ; Clear all of the fx overrides in the back buffer
  (clear-fx! [this]
  ; Clear the fx of a specific layer
             [this layer-id])
  ; Destroy terminal and end processing.
  (destroy! [this]))

```
# Events