---
layout: home
title: a propos
bg_color: "bg-black"
content_div1: "Mon Portfolio_"
content_div2: "**[ Accueil ]**"
content_div3: "**[ Mes Projets ]**"
content_div4: "**[ À propos ]**"
content_div5: "**[ Contact ]**"
content_div6: "**[ Qui suis-je ? ]**"
content_div7: "**[ Profil ]**"
content_div8: "**[ Compétences ]**"
content_div9: "**[ Mon univers ]**"
content_div11: "**[Prénom] :** Yousra"
content_div12: "**[Nom] :** Rouibi"
content_div13: "**[Âge] :** 26 ans"
content_div14: "**[Profil] :** Je suis développeuse web junior à l’univers créatif et sensible. J’aime concevoir des projets qui allient esthétique, sens et expérience utilisateur, en plaçant l’humain et la bienveillance au cœur de mon travail."
content_div15: "_HTML"
content_div16: "_CSS"
content_div17: "_TAILWIND CSS"
content_div18: "_JavaScript"
content_div19: "_PHP"
content_div20: "_Markdown"
content_div21: "_Jekyll"
content_div22: "Développement web et projets digitaux"
content_div23: "Écriture, lecture et storytelling"
content_div24: "Univers créatifs et artistiques"
content_div25: "Développement personnel et introspection"
content_div26: "Spiritualité et quête de sens"
content_div27: "Sciences"
---

<!-- header -->
  <header
      class="relative z-30 pl-4 pr-4 flex justify-between items-center w-full h-[5rem] "
    >
      <h1 class="font-terminal font-bold text-xl text-white">
        {{ page.content_div1 | markdownify }}
      </h1>
      <nav class="font-terminal space-x-4 flex flex-row justify-center items-center">
        <a
          href="{{ '/' | relative_url }}"
          class="text-white hover:text-cyan-400 transition-all duration-300 hover:scale-110"
        >
          {{ page.content_div2 | markdownify }}
        </a>
        <a
          href="{{ '/about/' | relative_url }}"
          class="text-white hover:text-cyan-400 transition-all duration-300 hover:scale-110"
        >
          {{ page.content_div4 | markdownify }}
        </a>
        <a
          href="{{ '/projects/' | relative_url }}"
          class="text-white hover:text-cyan-400 transition-all duration-300 hover:scale-110"
        >
          {{ page.content_div3 | markdownify }}
        </a>
        <a
          href="{{ '/contact/' | relative_url }}"
          class="text-white hover:text-cyan-400 transition-all duration-300 hover:scale-110"
        >
          {{ page.content_div5 | markdownify }}
        </a>
      </nav>
    </header>
<!-- fin header -->

<!-- video -->

<div class="fixed inset-0 w-full h-full z-0">
      <video autoplay loop muted playsinline class="w-full h-full object-cover">
        <source
          src="{{ '/assets/background.mp4' | relative_url }}"
          type="video/mp4"
        />
      </video>
</div>
<!-- fin video -->

<!-- main -->
<main class="absolute min-h-screen z-10 flex flex-col justify-end items-center p-6 fixed inset-0">
<div class="placement card absolute min-h-screen z-10 flex flex-row justify-around items-center p-6 fixed inset-0">
<!-- card numero 1 -->
  <div class="[perspective:1000px] w-[20rem] h-[35rem] group">
      <div
        class="relative w-full h-full duration-700 transition-all [transform-style:preserve-3d] group-hover:[transform:rotateY(180deg)]"
      >
        <div class="absolute inset-0 [backface-visibility:hidden] z-20">
          <div
            class="absolute -inset-1 bg-cyan-500/20 blur-xl opacity-50 group-hover:opacity-100 transition duration-1000"
          ></div>
          <div
            class="relative h-full w-full bg-cyan-950/30 backdrop-blur-md border-4 border-cyan-700 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center text-cyan-400 font-terminal font-bold text-[32px] p-6 text-center"
          >
            <div class="font-terminal absolute top-2 left-2 text-xs opacity-50">ID_01</div>
            <div class="text-[25px] font-terminal">{{ page.content_div6 | markdownify }}</div>
            <div
              class="font-terminal mt-4 text-sm font-normal animate-pulse text-green-500 italic"
            >
              [ SURVOLER POUR SCANNER ]
            </div>
          </div>
        </div>
        <div
          class="absolute inset-0 bg-neutral-900 border-4 border-cyan-500 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center [backface-visibility:hidden] [transform:rotateY(180deg)] p-2"
        >
          <img
            class="w-full h-full object-cover rounded-sm"
            src="{{ '/assets/yousra.jpeg' | relative_url }}"
            alt="photo professionnel"
          />
          <div class="absolute inset-0 border-[1px] border-cyan-500/20">
          </div>
        </div>
      </div>
    </div>

<!--  -->

<div class="[perspective:1000px] w-[20rem] h-[35rem] group">
      <div
        class="relative w-full h-full duration-700 transition-all [transform-style:preserve-3d] group-hover:[transform:rotateY(180deg)]"
      >
        <div class="absolute inset-0 [backface-visibility:hidden] z-20">
          <div
            class="absolute -inset-1 bg-cyan-500/20 blur-xl opacity-50 group-hover:opacity-100 transition duration-1000"
          ></div>
          <div
            class="relative h-full w-full bg-cyan-950/30 backdrop-blur-md border-4 border-cyan-700 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center text-cyan-400 font-terminal font-bold text-[32px] p-6 text-center"
          >
            <div class="font-terminal absolute top-2 left-2 text-xs opacity-50">ID_02</div>
            <div class="font-terminal text-[25px]">{{ page.content_div7 | markdownify }}</div>
            <div
              class="font-terminal mt-4 text-sm font-normal animate-pulse text-green-500 italic">
              [ SURVOLER POUR SCANNER ]
            </div>
          </div>
        </div>
        <div
          class="absolute inset-0 bg-neutral-900 border-4 border-cyan-500 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col items-center [backface-visibility:hidden] [transform:rotateY(180deg)] font-terminal">
          <div
            class="font-terminal text-green-500 text-[18px] text-justify flex flex-col items-start gap-9 p-2">
            <u class="font-terminal w-full font-bold text-green-500 text-[20px] text-center"
              >| Mon Profil |</u>
            {{ page.content_div11 | markdownify }} 
            {{ page.content_div12 | markdownify }} 
            {{ page.content_div13 | markdownify }} 
            {{ page.content_div14 | markdownify }}
          </div>
          <div class="absolute inset-0 border-[1px] border-cyan-500/20 pointer-events-none"
          ></div>
        </div>
      </div>
</div>

<!--  -->

<div class="[perspective:1000px] w-[20rem] h-[35rem] group">
      <div
        class="relative w-full h-full duration-700 transition-all [transform-style:preserve-3d] group-hover:[transform:rotateY(180deg)]"
      >
        <div class="absolute inset-0 [backface-visibility:hidden] z-20">
          <div
            class="absolute -inset-1 bg-cyan-500/20 blur-xl opacity-50 group-hover:opacity-100 transition duration-1000"
          ></div>
          <div
            class="relative h-full w-full bg-cyan-950/30 backdrop-blur-md border-4 border-cyan-700 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center text-cyan-400 font-terminal font-bold text-[32px] p-6 text-center"
          >
            <div class="font-terminal absolute top-2 left-2 text-xs opacity-50">ID_03</div>
            <div class="font-terminal text-[25px]">{{ page.content_div8 | markdownify }}</div>
            <div
              class="font-terminal mt-4 text-sm font-normal animate-pulse text-green-500 italic"
            >
              [ SURVOLER POUR SCANNER ]
            </div>
          </div>
        </div>
        <div
          class="absolute font-terminal text-[20px] inset-0 bg-neutral-900 border-4 border-cyan-500 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center [backface-visibility:hidden] [transform:rotateY(180deg)] p-2"
        >
          <div
            class="font-terminal text-green-500 text-justify flex flex-col items-center gap-10 p-2"
          >
            <u class="font-terminal font-bold text-green-500 text-[20px]">Mes Compétences</u>
            {{ page.content_div15 | markdownify }} 
            {{ page.content_div16 | markdownify }} 
            {{ page.content_div17 | markdownify }} 
            {{ page.content_div18 | markdownify }} 
            {{ page.content_div19 | markdownify }} 
            {{ page.content_div20 | markdownify }} 
            {{ page.content_div21 | markdownify }}
          </div>
          <div
            class="absolute inset-0 border-[1px] border-cyan-500/20 pointer-events-none"
          ></div>
        </div>
      </div>
    </div>
<!--  -->

<div class="[perspective:1000px] w-[20rem] h-[35rem] group">
      <div
        class="relative w-full h-full duration-700 transition-all [transform-style:preserve-3d] group-hover:[transform:rotateY(180deg)]"
      >
        <div class="absolute inset-0 [backface-visibility:hidden] z-20">
          <div
            class="absolute -inset-1 bg-cyan-500/20 blur-xl opacity-50 group-hover:opacity-100 transition duration-1000"
          ></div>
          <div
            class="relative h-full w-full bg-cyan-950/30 backdrop-blur-md border-4 border-cyan-700 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center text-cyan-400 font-terminal font-bold text-[32px] p-6 text-center"
          >
            <div class="font-terminal absolute top-2 left-2 text-xs opacity-50">ID_04</div>
            <div class="font-terminal text-[25px]">{{ page.content_div9 | markdownify }}</div>
            <div
              class="font-terminal mt-4 text-sm font-normal animate-pulse text-green-500 italic"
            >
              [ SURVOLER POUR SCANNER ]
            </div>
          </div>
        </div>
        <div
          class="absolute font-terminal text-center text-[17px] inset-0 bg-neutral-900 border-4 border-cyan-500 shadow-[10px_10px_0px_0px_rgba(6,182,212,0.5)] flex flex-col justify-center items-center [backface-visibility:hidden] [transform:rotateY(180deg)] p-2">
          <u class="font-terminal font-bold text-green-500 text-center text-[20px] mb-5">Mon Univers</u>
          <div class="font-terminal text-green-500 flex flex-col items-center gap-8 p-2">
            {{ page.content_div22 | markdownify }}
            {{ page.content_div23 | markdownify }} 
            {{ page.content_div24 | markdownify }} 
            {{ page.content_div25 | markdownify }} 
            {{ page.content_div26 | markdownify }}
            {{ page.content_div27 | markdownify }}
          </div>
          <div
            class="absolute inset-0 border-[1px] border-cyan-500/20 pointer-events-none"></div>
        </div>
      </div>
    </div>
</div>

  <a class="w-[10rem] h-[3rem] z-20 mb-10 bg-cyan-950/40 text-white font-terminal font-bold flex justify-center items-center border-2 border-solid border-cyan-500 shadow-[4px_4px_0px_0px_rgba(6,182,212,1)] hover:shadow-[2px_2px_0px_0px_rgba(6,182,212,1)] hover:translate-x-[2px] hover:translate-y-[2px] active:shadow-none active:translate-x-[4px] active:translate-y-[4px] transition-all duration-150 cursor-pointer active:bg-green-500 active:text-white" href="{{ '/projects/' | relative_url }}">
  {{ page.content_div3 | markdownify }}</a>
</main>
