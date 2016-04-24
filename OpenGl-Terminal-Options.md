# Layer Groups

# Opts

## `make-terminal` parameters

The terminal creation function `make-terminal` takes two parameters: `layer-order` and `opts`.

`layer-order` a vector of layer identifiers. The order specifies the ordering of layers from bottommost to topmost.
Most often this will be a series of keywords like [:base :text :fx :ui].

All options are optional. If none are specified an empty map {} may passed to `make-terminal`.
```clojure
(def example-options
  :title            ; String to use in window's title bar
  :columns          ; Terminal width in characters
  :rows             ; Terminal height in characters
  :default-fg-color ; [red green blue] color to use as default foreground color. (0-255)
  :default-bg-color ; [red green blue] color to use as default background color. (0-255)
  :windows-font     ; TTFFont or CP437Font to use on Windows platform. 
  :else-font        ; TTFFont or CP437Font to use on Linux and OS X platforms. 
  :icon-paths       ; Vector of paths to icons. eg: ["icons/16x16.png", "icons/32x32.png", "icons/128x128.png"]
                    ; Three paths for icons of three sizes must be given in this order: 16x16, 32x32, 128x128
  :fx-shader        ; Omit or specify a map wih
                    ; {:name ;"retro.fs" or path to GLSL fragment shader
                    ;  :uniforms ; a vector of vectors. Each element contains a ["name", value] pair like so
                    ;             [["time" 0]
                    ;              ["noise" 0.0016]
                    ;              ["colorShift" 0.0001]
                    ;              ["scanlineDepth" 0.94]
                    ;              ["brightness" 0.68]
                    ;              ["contrast" 2.46]]
                    )
```


