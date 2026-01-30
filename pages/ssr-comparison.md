# SSR — Rails Way vs. Next.js Way

<div class="grid grid-cols-2 gap-4 mt-3">

<div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
  <h3 class="text-xs font-bold text-blue-400 mb-1">Next.js (React-heavy SSR)</h3>
  <p class="text-gray-400 text-xs leading-tight">Server renders HTML → browser downloads JS bundle → "hydrates" to make it interactive.</p>
</div>

<div v-click class="bg-gray-800/50 rounded-lg p-2 border border-emerald-700">
  <h3 class="text-xs font-bold text-emerald-400 mb-1">Rails 8 (HTML-first SSR)</h3>
  <p class="text-gray-400 text-xs leading-tight">Server sends finished HTML. No hydration — interactivity baked into HTML via Hotwire.</p>
</div>

</div>

<h3 v-click class="text-xs font-bold text-amber-400 mt-3 mb-1">Why I switched from Next.js</h3>

<div class="grid grid-cols-2 gap-3">

<div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
  <p class="text-white font-semibold text-xs leading-tight">⚡ Zero Hydration Pain</p>
  <p class="text-gray-400 text-xs leading-tight">No CLS or waiting for JS to "wake up". Interactive on first paint.</p>
</div>

<div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
  <p class="text-white font-semibold text-xs leading-tight">🗄️ Database Directness</p>
  <p class="text-gray-400 text-xs leading-tight">No API layer needed. Views talk directly to ActiveRecord.</p>
</div>

<div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
  <p class="text-white font-semibold text-xs leading-tight">🎯 Unified State</p>
  <p class="text-gray-400 text-xs leading-tight">DB updates → HTML updates. No Server vs Client State juggling.</p>
</div>

<div v-click class="bg-gray-800/50 rounded-lg p-2 border border-gray-700">
  <p class="text-white font-semibold text-xs leading-tight">🚀 Developer Productivity</p>
  <p class="text-gray-400 text-xs leading-tight">One Ruby model serves the entire stack. No duplicate interfaces.</p>
</div>

</div>

<!--
Most of you guys probably love Next.js for its SSR, but Rails 8 takes a different approach. Instead of the 'render on server, then re-render on client' cycle (Hydration), Rails just sends the final HTML over the wire. It's simpler because you don't need an API bridge to talk to your database, and it's faster to build because you aren't managing two separate worlds. For Gaiare, this meant I could build complex interactive features in hours, not days, without ever touching a JSON API.
-->
