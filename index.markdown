---
layout: home
title: accueil
bg_color: "bg-black"
content_div1: "Ton navigateur ne supporte pas la vidéo."
content_div3: "**[ Entrez ]**"
content_div4: "**[ Bienvenue_dans_mon_portfolio ]**"
---

<section>
  <div class="fixed inset-0 w-full h-full z-0">
    <video
      autoplay
      loop
      muted
      playsinline
      class="w-full h-full object-cover">
      <source
        src="{{ '/assets/background.mp4' | relative_url }}"
        alt="C'est une video de fond avec des élements graphique qui ont une animation pulse"
        type="video/mp4"/>
    </video>
  </div>
</section>

<section class="absolute z-1 w-auto min-w-full min-h-full max-w-full object-cover top-0 bg-black/20 flex flex-col justify-center items-center">
  <div class="inline-block mb-[3rem]">
    <h1 class="text-[5rem] font-terminal font-bold px-6 py-2 text-cyan-500 bg-cyan-950/20 border-4 border-cyan-700 shadow-[8px_8px_0px_0px_rgba(6,182,212,0.5)] overflow-hidden whitespace-nowrap animate-[typing_3.5s_steps(30,end)_forwards]">
          {{ page.content_div4 | markdownify }}
    </h1>
  </div>
  <a class="w-[10rem] h-[3rem] bg-cyan-950/40 text-cyan-500 font-terminal font-bold flex justify-center items-center border-2 border-solid border-cyan-500 shadow-[4px_4px_0px_0px_rgba(6,182,212,1)]  hover:translate-x-[2px] hover:translate-y-[2px] active:shadow-none active:translate-x-[4px] active:translate-y-[4px] transition-all duration-150 cursor-pointer active:bg-green-500 active:text-white"
        href="{{ '/about/' | relative_url }}">
        {{ page.content_div3 | markdownify }}
  </a>
</section>
