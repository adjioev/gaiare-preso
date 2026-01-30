---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: /ray_charles.png
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---

<div class="absolute top-14 left-0 right-0 text-center">

<h1 class="text-amber-400" style="text-shadow: 2px 2px 8px rgba(0,0,0,0.8);">Georgia is on my mind...</h1>

<p class="text-white/90" style="text-shadow: 1px 1px 4px rgba(0,0,0,0.6);">TechComics by Alex</p>

</div>

<div @click="$slidev.nav.next" class="absolute bottom-10 left-0 right-0 text-center py-1" hover:bg="white op-10">
  Let's go! <carbon:arrow-right />
</div>

---

# Let's pick a topic

<div class="grid grid-cols-2 gap-8 mt-12">

<div class="text-left text-2xl space-y-6">

<div v-click class="p-4 rounded-lg hover:bg-white/10 cursor-pointer">
  🍷 Georgian wine
</div>

<div v-click class="p-4 rounded-lg hover:bg-white/10 cursor-pointer">
  💃 Georgian dancing
</div>

<div v-click class="p-4 rounded-lg hover:bg-white/10 cursor-pointer">
  🏛️ Georgian architecture
</div>

<div v-click class="p-4 rounded-lg hover:bg-white/10 cursor-pointer">
  🐱 Street cats and dogs of Georgia
</div>

</div>

<div class="flex items-center justify-center">
  <img v-click="1" v-show="$clicks === 1" src="/wine.jpg" class="max-h-80 rounded-xl shadow-xl" />
  <img v-show="$clicks === 2" src="/dacning.jpeg" class="max-h-80 rounded-xl shadow-xl" />
  <img v-show="$clicks === 3" src="/buildings.jpg" class="max-h-80 rounded-xl shadow-xl" />
  <img v-show="$clicks >= 4" src="/kimchi_dog.jpg" class="max-h-80 rounded-xl shadow-xl" />
</div>

</div>

---
class: text-center
---

# Ready for a much better topic?

<div v-click class="mt-8">
  <h2 class="text-5xl text-amber-400 font-bold" style="text-shadow: 2px 2px 8px rgba(0,0,0,0.6);">
    🚗 Georgian driving theory test!
  </h2>
</div>

<div class="grid grid-cols-2 gap-8 mt-6">
  <div class="flex items-center justify-center">
    <img v-click="2" src="/driving_test.webp" class="h-56 rounded-xl shadow-xl object-cover" />
  </div>
  <div class="flex items-center justify-center">
    <img v-click="4" src="/australia_ffs.png" class="h-56 rounded-xl shadow-xl object-cover" />
  </div>
</div>

<p v-click="3" class="text-xl text-gray-300 mt-4">I know what you're thinking right now, guys...</p>

---
layout: two-cols
class: px-4
---

# My Story

<div class="pr-4">

## 😱 The "Oh No" Moment

<p class="text-gray-300 text-sm mt-2">
"It started in Georgia. I was enjoying the mountains and the food... until I looked at my Aussie license. <strong class="text-red-400">Expired.</strong> I was suddenly driving illegally in a foreign country."
</p>

<img src="/comics_story/story_1.png" class="mt-4 rounded-xl shadow-xl max-h-44" />

</div>

::right::

<div v-click class="pl-4 mt-12">

## 💻 Computer Says "You're Too Old"

<p class="text-gray-300 text-sm mt-2">
"I tried to renew online. But the Aussie Gov website threw an error saying I needed a mandatory blood pressure check. Apparently, I had to fly 14,000km just to prove I wasn't dead."
</p>

<img src="/comics_story/story_2.png" class="mt-4 rounded-xl shadow-xl max-h-44" />

</div>

---
layout: two-cols
class: px-4
---

# My Story

<div class="pr-4">

## 💸 The $400 Paper Chase

<p class="text-gray-300 text-sm mt-2">
"So I tried the hard way. DHL, translators, notaries. I spent weeks and $400 just to get a stack of stamped papers sent across the world."
</p>

<img src="/comics_story/story_3.png" class="mt-4 rounded-xl shadow-xl max-h-44" />

</div>

::right::

<div v-click class="pl-4 mt-12">

## 🚔 Lost in Translation

<p class="text-gray-300 text-sm mt-2">
"In Oz, Class 'C' is Car. In Georgia? It's a Heavy Truck. I tried to explain the logic, but they didn't like it. I was literally escorted out of the building by two cops."
</p>

<div class="relative mt-4 h-44">
  <Transition name="pop" mode="out-in">
    <img v-if="$clicks <= 1" key="story" src="/comics_story/story_4.png" class="rounded-xl shadow-xl max-h-44" />
    <img v-else key="wham" src="/comics_story/wham.png" class="rounded-xl shadow-xl max-h-44" />
  </Transition>
</div>
<span v-click="2" class="hidden" />

<style>
.pop-enter-active { animation: pop-in 0.4s ease-out; }
.pop-leave-active { animation: pop-in 0.2s ease-in reverse; }
@keyframes pop-in {
  0% { transform: scale(0); opacity: 0; }
  70% { transform: scale(1.1); }
  100% { transform: scale(1); opacity: 1; }
}
</style>

</div>

---
layout: two-cols
class: px-4
---

# My Story

<div class="pr-4">

## 📚 The Grind

<p class="text-gray-300 text-sm mt-2">
"My only option left? Sit the local exam. 1,250 questions. I spent a month memorizing road rules that felt like riddles. I stopped sleeping. I started hallucinating traffic cones."
</p>

<img src="/comics_story/story_5.png" class="mt-4 rounded-xl shadow-xl max-h-44" />

</div>

::right::

<div v-click class="pl-4 mt-12">

## ❌ So Close, Yet So Far

<p class="text-gray-300 text-sm mt-2">
"Exam day came. I was confident. Result? Failed. I made three mistakes. Just three! But that was enough to flunk me. It felt like a personal insult."
</p>

<img src="/comics_story/story_6.png" class="mt-4 rounded-xl shadow-xl max-h-44" />

</div>

---
class: text-center
---

## 💡 The Solution

<div class="flex flex-col items-center mt-6">

<p class="text-gray-300 text-lg max-w-2xl">
"I got angry. I shoved my useless notes off the desk and decided: if I can't learn it this way, I'll code a better way. I will build <strong class="text-amber-400">GAIARE</strong> — an AI driving tutor that actually makes sense!"
</p>

<div class="relative mt-8" style="perspective: 800px;">
  <img v-click v-show="$clicks <= 1" src="/comics_story/story_7.png" class="rounded-xl shadow-xl max-h-72 flip-out" />
  <div v-click="2" v-show="$clicks >= 2" class="text-center flip-in">
    <p class="text-5xl font-bold text-amber-400">გაიარე</p>
    <p class="text-2xl text-gray-300 mt-4">GAIARE — "to pass" (the exam)</p>
    <p class="text-gray-500 mt-2 italic">Georgian: გაიარე გამოცდა — pass the exam</p>
  </div>
</div>

</div>

<style>
.flip-in { animation: flipIn 0.6s ease-out both; }
.flip-out { transition: transform 0.3s ease-in, opacity 0.3s ease-in; }
.flip-out[style*="display: none"] { transform: rotateY(90deg); opacity: 0; }
@keyframes flipIn {
  0% { transform: rotateY(-90deg); opacity: 0; }
  100% { transform: rotateY(0deg); opacity: 1; }
}
</style>

---
class: text-center
---

# Original Idea

<div class="grid grid-cols-[1fr_auto] gap-8 mt-6 items-center">

<div class="text-left">

<p class="text-gray-300 text-lg">I wanted to build this the "right" way.</p>

<p v-click class="text-gray-300 text-lg mt-4">So I grabbed the <strong class="text-blue-400">2025 Starter Pack:</strong></p>

<p v-click class="text-gray-300 mt-3 ml-4">☁️ Serverless Backend (Supabase)</p>
<p v-click class="text-gray-300 mt-2 ml-4">⚡ Edge Functions</p>
<p v-click class="text-gray-300 mt-2 ml-4">🖼️ Nuxt 3 + S3</p>

<p v-click class="text-gray-300 text-lg mt-4">I've done this before. I know what I'm doing.</p>

<p v-click class="text-2xl mt-6 text-red-400 font-bold">...but then</p>

</div>

<div>
  <img src="/comics_story/scalable.png" class="rounded-xl shadow-xl max-h-80" />
</div>

</div>

---
layout: two-cols
class: px-4
---

# Reality...

<div class="pr-4">

<p v-click class="text-gray-300 mt-4">
<strong class="text-red-400">The Database:</strong> Supabase "paused" my project while I slept. Serverless = Database-less.
</p>

<p v-click class="text-gray-300 mt-4">
<strong class="text-amber-400">The Framework:</strong> Nuxt kept pulling me into server-side routing wars. I came to build UI, not fight the framework.
</p>

<p v-click class="text-gray-300 mt-4">
<strong class="text-green-400">The Costs:</strong> Hosting, DB, Auth, Storage — every service wants $20/month. I became a Professional Invoice Manager.
</p>

<p v-click class="text-gray-300 mt-4">
<strong class="text-white">The Result:</strong> I spent more time wiring services together than building my actual product.
</p>

</div>

::right::

<div v-click="2" class="pl-4 flex items-center justify-center h-full">
  <img src="/comics_story/money_grap.png" class="rounded-xl shadow-xl max-h-96" />
</div>

---
layout: two-cols
class: px-4
---

# Expert Advice

<div class="pr-4">

<p v-click class="text-gray-300 mt-4">
I needed to cut costs and simplify my stack.
</p>

<p v-click class="text-gray-300 mt-4">
So, I decided to visit my barber to hear the latest tech rumors.
</p>

<p v-click class="text-gray-300 mt-4">
I expected him to say: <em>"Rewrite the kernel in C."</em>
</p>

<p v-click class="text-gray-300 mt-4">
Instead, he said:
</p>

<p v-click class="text-3xl mt-4 text-red-400 font-bold">
"Just use Ruby on Rails."
</p>

<p v-click class="text-gray-400 mt-2 italic">
...Wow. Is he getting old?
</p>

</div>

::right::

<div v-click="5" class="pl-4 flex items-center justify-center h-full">
  <img src="/comics_story/linus_barber.png" class="rounded-xl shadow-xl max-h-96" />
</div>

---
layout: two-cols
class: px-4
---

# Software Necromancy

<div class="pr-4">

<p v-click class="text-gray-300 mt-4">
The last time I touched this tech was ages ago at Optus.
</p>

<p v-click class="text-gray-300 mt-4">
Everyone told me: <em>"It's dead. Leave it buried."</em>
</p>

<p v-click class="text-gray-300 mt-4">
But when I grabbed the shovel, I realized the terrifying truth...
</p>

<p v-click class="text-3xl mt-4 text-red-400 font-bold">
It wasn't dead. It was buried alive.
</p>

</div>

::right::

<div v-click="4" class="pl-4 flex items-center justify-center h-full">
  <img src="/comics_story/ruby_grave.png" class="rounded-xl shadow-xl max-h-96" />
</div>

---
class: text-center
---

<div class="flex flex-col items-center justify-center h-full">

<p class="text-2xl text-gray-300">
...and it was evolving.
</p>

<p v-click class="text-5xl mt-8 text-amber-400 font-bold">
So let's find out what it became.
</p>

</div>

---
src: ./pages/solid-trifecta.md
---

---
src: ./pages/kamal-deploy.md
---

---
src: ./pages/sqlite-production.md
---

---
src: ./pages/hotwire.md
---

---
src: ./pages/stimulus.md
---

---
src: ./pages/ssr-comparison.md
---

---
src: ./pages/gaiare-architecture.md
---

---
src: ./pages/gaiare-detailed.md
---

---
src: ./pages/fsrs.md
---

---
src: ./pages/demo-transition.md
---

---
src: ./pages/any-questions.md
---
