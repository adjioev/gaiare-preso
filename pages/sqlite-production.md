# SQLite in Production
<p class="text-gray-400">The Single-File Database + Real-Time Backups</p>

<div class="grid grid-cols-3 gap-6 mt-8">

<div v-click class="bg-gray-800/50 rounded-xl p-6 border border-gray-700">
  <div class="text-3xl mb-3">🏎️</div>
  <h3 class="text-xl font-bold text-rose-400 mb-2">Performance</h3>
  <p class="text-gray-300 text-sm">Thousands of writes/sec on NVMe. No database server to manage — your entire app data is one file.</p>
</div>

<div v-click class="bg-gray-800/50 rounded-xl p-6 border border-gray-700">
  <div class="text-3xl mb-3">📦</div>
  <h3 class="text-xl font-bold text-yellow-400 mb-2">Zero-Config</h3>
  <p class="text-gray-300 text-sm">No Postgres, no connection pools. Rails 8 ships with SQLite as the default — Solid Queue, Cache & Cable all run on it.</p>
</div>

<div v-click class="bg-gray-800/50 rounded-xl p-6 border border-gray-700">
  <div class="text-3xl mb-3">🛡️</div>
  <h3 class="text-xl font-bold text-teal-400 mb-2">Litestream Backup</h3>
  <p class="text-gray-300 text-sm">Streams every WAL change to S3 in real time. Server dies? Restore to the exact second. Cost: €1/mo.</p>
</div>

</div>

<!--
I went with SQLite for Gaiare. On a Hetzner ARM VPS with NVMe drives, it handles millions of requests a month. No database server to configure, no connection strings — just one file. And Litestream makes it production-safe: it watches the write-ahead log and streams every change to S3 in real time. If the server catches fire, I restore to the exact second before the crash. Total backup cost: about one euro a month.

Hetzner details: CAX11 ARM instance — 2 vCPUs, 4GB RAM, 40GB NVMe, 20TB traffic — all for €3.49/month (~$5.70 AUD). That's less than a coffee in Sydney.
-->
