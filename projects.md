---
layout: home
title: mes projets
content_div1: "Mon Portfolio_"
content_div2: "**[ Accueil ]**"
content_div3: "**[ Mes Projets ]**"
content_div4: "**[ À propos ]**"
content_div5: "**[ Contact ]**"
content_div6: "**[ Mes_Projets ]**"
---

<!-- header -->
  <header
      class="relative z-30 pl-4 pr-4 flex justify-between items-center w-full h-[5rem]"
    >
      <h1 class="font-bold text-xl text-white">
        {{ page.content_div1 | markdownify }}
      </h1>
      <nav class="space-x-4 flex flex-row justify-center items-center">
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
<div
      class="flex flex-col justify-center items-center inset-0 w-full h-full z-0 mb-[50px]"
    >
      <div
        class="first-rectangle h-auto min-w-full flex flex-col justify-center items-center"
      >
        <div
          class="container mobile:mt-4 tablette:mt-6 mt-8 mobile:gap-6 tablette:gap-8 gap-y-20 h-auto min-w-full flex flex-col justify-evenly items-center"
        >
          <div class="container-for-title z-10">
            <h2
              class="title-section mobile:text-[1.75rem] tablette:text-[2.13rem] text-[2.5rem] font-mono font-bold text-cyan-400 text-center px-4 tracking-tighter uppercase"
            >
              {{ page.content_div6 | markdownify }}
            </h2>
          </div>
          <div
            class="card-container flex flex-col flex-wrap justify-center items-center mobile:gap-6 tablette:gap-8 gap-16 w-full max-w-[87.5rem] mx-auto px-4">
            {% for project in site.projects %}
            <div
              class="card card1 mobile:w-full tablette:w-[65rem] w-[70rem] h-auto relative bg-cyan-950/20 backdrop-blur-md border-4 border-cyan-700 shadow-[12px_12px_0px_0px_rgba(6,182,212,0.4)]"
            >
              <div class="relative border-b-2 border-cyan-800 overflow-hidden">
                <img
                  class="h-auto w-full object-cover opacity-90 hover:opacity-100 transition-opacity duration-500"
                  src="{{ project.project_image | relative_url }}"
                  alt="{{ project.title }}"
                />
              </div>
              <div
                class="description font-mono text-justify h-auto flex flex-col gap-y-[15px] p-8 text-white"
              >
                <span
                  class="title-card font-mono font-bold text-[1.5rem] text-white leading-tight uppercase tracking-tight"
                >
                  {{ project.content_div7 | markdownify }}
                </span>
                <p
                  class="description-formation font-mono text-sm leading-relaxed line-clamp-2"
                >
                  {{ project.content_div8 | markdownify }}
                </p>
                <div class="flex flex-row justify-start gap-8 mt-4 w-full">
                  <a
                    class="font-mono text-cyan-400 text-sm font-bold underline decoration-cyan-500 underline-offset-8 hover:text-white transition-colors"
                    href="{{ project.site_url | relative_url }}"
                  >
                    [ VOIR_PROJET ]
                  </a>
                  <a
                    class="font-mono text-fuchsia-500 text-sm font-bold underline decoration-fuchsia-600 underline-offset-8 hover:text-white transition-colors"
                    href="{{ project.github_url | relative_url }}"
                  >
                    [ GITHUB_SRC ]
                  </a>
                   <span
                    class="font-mono text-green-500 text-sm font-bold underline decoration-green-600 underline-offset-8"
                    href="{{ project.github_url | relative_url }}"
                  >
                    {{ project.content_div9 | markdownify }}
                  </span>
                </div>
              </div>
            </div>
            {% endfor %}
          </div>
        </div>
      </div>
    </div>
