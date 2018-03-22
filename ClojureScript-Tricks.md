## Attach event handler to webm

```clojure
(let [video (.getElementById js/document "webm")]
  (.addEventListener video "ended" #(.reload js/window.location)))
```