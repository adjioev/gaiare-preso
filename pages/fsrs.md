---
class: px-4
---

# FSRS — Spaced Repetition

<div class="grid grid-cols-[280px_1fr] gap-4 mt-2">

<div class="text-sm">

<p v-click class="text-gray-300 mt-3">
<strong class="text-amber-400">Free Spaced Repetition Scheduler</strong> — open-source algorithm that replaced Anki's SM-2.
</p>

<p v-click class="text-gray-300 mt-3">
Each question has <strong class="text-blue-400">stability</strong> (days until 90% recall) and <strong class="text-red-400">difficulty</strong> (0–10).
</p>

<p v-click class="text-gray-300 mt-3">
After each answer, FSRS updates both and schedules the next review at the optimal moment.
</p>

<p v-click class="text-gray-300 mt-3">
<strong class="text-green-400">Result:</strong> students focus on what they're about to forget — not what they already know.
</p>

</div>

<div class="flex items-center justify-center">
  <img v-click src="/fsrs_ig.png" class="rounded-xl shadow-xl max-h-[440px]" />
</div>

</div>

<!--
FSRS stands for Free Spaced Repetition Scheduler. It's the algorithm that replaced SM-2 in Anki and is now considered state-of-the-art for spaced repetition. Each question in Gaiare has two key parameters: stability — how many days until recall drops to 90%, and difficulty — a score from 0 to 10. After every answer, FSRS recalculates both and schedules the next review at the optimal time. This means students spend their time on questions they're about to forget, not ones they already know. It's implemented as a pure Ruby service with no external dependencies.
-->
