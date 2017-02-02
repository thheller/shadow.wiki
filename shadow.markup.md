# shadow.markup

Basically "CSS in CLJ(S)".

See: [css-in-js](https://github.com/search?q=topic%3Acss-in-js&type=Repositories) for all sorts of JS implementations and some other thoughts on the subject. The goal is to prevent [this](http://mrmrs.io/writing/2016/03/24/scalable-css/), which is exactly how my CSS always ended up for every project over the last XX years.

```clojure
(require '[shadow.markup.css :as css :refer (defstyled)])

(defstyled h1 :h1
 [env]
 {:color "red"})

(h1 {} "hello world")
```

## Clojure

In Clojure this produces a string of the HTML.

```html
<h1 class="user--h1">hello world</h1>
```

In addition you can call `(css/generate-css-for-elements {} [h1])` to produce the CSS. How you get that into your page is left to you. (I'm still messing around with ideas)

```css
h1.user--h1 {
  color: red;
}
```

## ClojureScript + React

In ClojureScript this produces a `ReactElement`, so you should be able to use it with `React` directly or any wrapper that understands `ReactElement` (ie. `om`, `om.next`. It is basically what `om.dom` does plus CSS). The CSS is automatically created and injected when you use the element the first time. No more setup required.

I haven't figured out how to do sharing yet (ie. CLJ already generated the CSS, CLJS will again). Also no idea how I would handle this for server-side JS + `ReactDOMServer`, not a goal of mine.


### Internals

`defstyled` is a rather simple macro, all it does is this:

`(def h1 (css/element* "h1" "user--h1" (fn [env] {:color "red"}))`

which creates a `StyledElement` with `el-type`=`"h1"` and `el-selector`=`"user--h1"` and a `style-fn`. the `user--h1` is generated based on the `ns` you are in (defaults to `user` in case of a CLJ REPL) and the name of the `def`. The `style-fn` is given a CSS environment (explained later) and is expected to produce a normal map with certain rules. No macro is used here, it is all plain Clojure. You can use merge, call functions, etc.

#### CSS Maps

The CSS map must follow some simple rules. Keys are either keywords or strings.

Keywords are treated as a css property and must have valid css value associated. Most of them should be strings, numbers are treated at pixels (`{:font-size 14}` => `"font-size: 14px;"`), vectors are treated as collection of values (`{:padding [0 10]}` => `"padding: 0 10px;"`).

Strings are treated as nested selectors and their value must be another CSS map. They must contain an `&` to place the original selector.

```clojure
(defstyled h1 :h1
 [env]
 {:color "red"
  "&.center"
  {:text-align "center"}})

(h1 {:classes ["center"]} "hello world")

;; => <h1 class="user--h1 center">hello world</h1>
```

`(css/generate-css-for-elements {} [h1])` now produces and additional rule. This rule is intentionally specific to avoid conflicts with other elements. The "engine" will replace the `&` with `h1.user--h1`, so placement of the `&` is important but should allow almost any combination of CSS selector I could come up with so far. (FIXME: mention `%` and referring other elements).

```css
h1.user--h1 {
  color: red;
}

h1.user--h1.center {
  text-align: center;
}
```

## Actual Example

```clojure
(defstyled slider :div
  [env]
  (let [height 18]
    {:height height
     :position "relative"
     :overflow "hidden"
     :margin-bottom 4
     :cursor "pointer"

     "&:focus"
     {:outline "none"}

     "& .goog-slider-thumb"
     {:-webkit-appearance "none"
      :border "1px solid #fff"
      :border-radius 10
      :background (-> env :colors :primary)
      :cursor "pointer"
      :height height
      :width height
      :position "absolute"
      :overflow "hidden"
      }}))
```