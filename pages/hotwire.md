# Hotwire — Turbo Frames & Streams
<p class="text-gray-400">SPA-like interactivity without writing JavaScript</p>

<div class="grid grid-cols-2 gap-6 mt-6">

<div>
  <h3 v-click class="text-sm font-bold text-blue-400 mb-2">🪟 Turbo Frames — The "Window" Pattern</h3>
  <div v-after class="space-y-2">
    <div class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
      <p class="text-gray-400 text-xs">Wrap HTML in <code class="text-amber-300">&lt;turbo-frame&gt;</code>. On click, only that frame gets replaced — the rest of the page stays untouched.</p>
    </div>
    <ul class="space-y-1 text-xs text-gray-300">
      <li>✏️ <strong>Inline editing</strong> — edit without leaving the list</li>
      <li>📑 <strong>Tabbed views</strong> — switch instantly, no reload</li>
      <li>⏳ <strong>Lazy loading</strong> — load heavy parts on demand</li>
    </ul>
  </div>
</div>

<div>
  <h3 v-click class="text-sm font-bold text-purple-400 mb-2">🎯 Turbo Streams — Surgical DOM Updates</h3>
  <div v-after class="space-y-2">
    <div class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
      <p class="text-gray-400 text-xs">Server sends <code class="text-amber-300">append</code>, <code class="text-amber-300">replace</code>, <code class="text-amber-300">remove</code> instructions targeting specific CSS IDs. Combine with WebSockets for real-time push.</p>
    </div>
    <ul class="space-y-1 text-xs text-gray-300">
      <li>💬 <strong>Live feeds</strong> — messages appear instantly</li>
      <li>📊 <strong>Dashboards</strong> — update counters in real time</li>
      <li>❤️ <strong>Multi-update</strong> — one action updates many elements</li>
    </ul>
  </div>
</div>

</div>

<!--
Turbo Frames and Turbo Streams are the two halves of Hotwire's Turbo library. Frames let you break the page into independent windows — click inside a frame and only that part gets replaced. Streams go further: the server sends surgical DOM instructions like append, replace, remove. Hook it up to Action Cable WebSockets and you get real-time push updates without writing a single line of JavaScript. Chat messages, live counters, notifications — all from server-rendered HTML.
-->
