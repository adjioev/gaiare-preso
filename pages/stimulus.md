# Stimulus — The "Modest" JavaScript
<p class="text-gray-400">"HTML you own" — sprinkle behavior onto existing markup</p>

<div class="grid grid-cols-2 gap-4 mt-4">

<div>
  <div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700 mb-2">
    <p class="text-white font-semibold text-xs">🧩 Philosophy</p>
    <p class="text-gray-400 text-xs leading-tight">Instead of giant JS components, "sprinkle" behavior onto HTML using <code class="text-amber-300">data-*</code> attributes.</p>
  </div>
  <div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700 mb-2">
    <p class="text-white font-semibold text-xs">🔗 The Bridge</p>
    <p class="text-gray-400 text-xs leading-tight"><code class="text-amber-300">data-controller</code> connects HTML directly to a JS class. That's it.</p>
  </div>
  <h3 v-click class="text-xs font-bold text-emerald-400 mb-1">Best for</h3>
  <ul v-after class="space-y-1 text-xs text-gray-300">
    <li>🎨 <strong>UI Sprinkles</strong> — Dropdowns, modals, tooltips</li>
    <li>📋 <strong>Interactivity</strong> — Copy-to-clipboard, character counters</li>
    <li>🔌 <strong>Third-party Glue</strong> — Connect libraries like flatpickr</li>
  </ul>
</div>

<div v-click>

```html
<!-- HTML -->
<div data-controller="hello">
  <input data-hello-target="name" type="text">
  <button data-action="click->hello#greet">
    Greet
  </button>
</div>
```

```js
// hello_controller.js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static targets = ["name"]
  greet() {
    alert(`Hello, ${this.nameTarget.value}!`)
  }
}
```

</div>

</div>

<!--
Stimulus is the "modest" JavaScript framework. The philosophy is simple: you don't build giant JS components. Instead, you sprinkle behavior onto your existing HTML using data attributes. A data-controller attribute connects a button to a JavaScript class, and that's your entire API. It's perfect for dropdowns, modals, copy-to-clipboard—all the little interactions that HTML alone can't handle. And when you need a complex library like a date picker, Stimulus is the glue that connects it to your Rails form.
-->
