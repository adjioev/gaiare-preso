# Gaiare — Architecture Overview
<p class="text-gray-400 !mb-0">The full stack on a single €3.49/month server</p>

<div class="flex justify-center mt-3">
<div class="grid grid-cols-5 gap-2.5 text-center text-xs max-w-3xl w-full">

<div class="col-span-5 bg-amber-500/20 border border-amber-500/50 rounded-lg py-2.5 px-3">
  <p class="text-amber-400 font-bold text-sm !my-0">🌐 Users → HTTPS → Kamal Proxy (auto SSL)</p>
</div>

<div class="col-span-5 bg-rose-500/15 border border-rose-500/40 rounded-lg py-2.5 px-3">
  <p class="text-rose-400 font-bold text-sm !my-0">🚀 Thruster + Rails 8</p>
  <p class="text-gray-400 !my-0">HTTP/2 proxy · Hotwire (Turbo + Stimulus) · Importmap</p>
</div>

<div class="col-span-2 bg-emerald-500/15 border border-emerald-500/40 rounded-lg py-2.5 px-3">
  <p class="text-emerald-400 font-bold text-sm !my-0">⚡ Solid Queue</p>
  <p class="text-gray-400 !my-0">Background jobs</p>
</div>

<div class="col-span-1 bg-blue-500/15 border border-blue-500/40 rounded-lg py-2.5 px-3">
  <p class="text-blue-400 font-bold text-sm !my-0">💾 Cache</p>
  <p class="text-gray-400 !my-0">Disk</p>
</div>

<div class="col-span-2 bg-purple-500/15 border border-purple-500/40 rounded-lg py-2.5 px-3">
  <p class="text-purple-400 font-bold text-sm !my-0">🔌 Solid Cable</p>
  <p class="text-gray-400 !my-0">WebSockets</p>
</div>

<div class="col-span-3 bg-yellow-500/15 border border-yellow-500/40 rounded-lg py-2.5 px-3">
  <p class="text-yellow-400 font-bold text-sm !my-0">🗄️ SQLite on NVMe</p>
  <p class="text-gray-400 !my-0">App DB · Queue DB · Cache DB · Cable DB</p>
</div>

<div class="col-span-2 bg-teal-500/15 border border-teal-500/40 rounded-lg py-2.5 px-3">
  <p class="text-teal-400 font-bold text-sm !my-0">🛡️ Litestream → S3</p>
  <p class="text-gray-400 !my-0">Real-time backup · €1/mo</p>
</div>

</div>
</div>

<!--
Here's the full picture. Everything runs on a single Hetzner ARM server for €3.49 a month. Kamal deploys a Docker container with Thruster as the HTTP/2 proxy — no Nginx needed. Rails 8 handles the web layer with Hotwire for interactivity. All three Solid services — Queue, Cache, and Cable — run on SQLite, so there's no Redis, no Postgres, no extra infrastructure. Litestream streams the database to S3 in real time for disaster recovery. The entire production stack is one server, one framework, one database file.
-->
