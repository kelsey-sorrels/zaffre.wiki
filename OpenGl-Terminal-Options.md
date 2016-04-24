## `create-terminal` parameters

The terminal creation function `create-terminal` takes three parameters: `group-map`, `opts`, and `f`.

# Layer Groups
Layer group are specified as a map. Each key is a `group-id` and each value is a map of options. Options must have these keys:

`:layers`: a sequence of layer identifiers. Keywords are encouraged, but not enforced.

`:columns`: the width of each layer.

`:rows`: the height of each layer.

`:pos`: the `[x y]` position of the layer in pixels. `[0 0]` is the default position.

`:font`: the layers of a group all use the same font.

# Opts
Terminal options are specified as a map. Opts must have these keys:

`screen-width`: width of the screen in pixels.
`screen-height`: height of the screen in pixels.

Opts may have these keys:

`:title`: the text to use in the windows title bar.

`:default-fg-color`: an `[r g b]` sequence in the range of 0-255.

`:default-bg-color`: an `[r g b]` sequence in the range of 0-255.

`:fullscreen`: `true` or `false`.

`:fx-shader`: a map with these keys: `:name` - a path to the shader, `:uniforms` - a list of entries where each entry is a `["uniformName" value]`.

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


