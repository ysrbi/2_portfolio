---
layout: home
title: contact
content_div1: "Mon Portfolio_"
content_div2: "**[ Accueil ]**"
content_div3: "**[ Mes Projets ]**"
content_div4: "**[ À propos ]**"
content_div5: "**[ Contact ]**"
content_div6: "**[ ME_CONTACTER ]**"
bg_color: "bg-black"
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

<!-- form -->

  <form
      class="h-auto pc:min-h-screen py-16 pc:py-20 px-4 flex flex-col justify-center items-center gap-y-10">
      <h2
        class="contact-title mobile:text-[30px] tablette:text-[36px] text-[45px] font-mono font-bold text-cyan-400 tracking-tighter z-10 uppercase">
        {{ page.content_div6 | markdownify }}
      </h2>
      <div class="line-contact z-10">
        <hr
          class="line w-[100px] h-[5px] bg-cyan-500 border-none -mt-6 shadow-[0_0_15px_rgba(6,182,212,0.8)]"/>
      </div>
      <div
        class="name-email flex flex-col tablette:flex-row gap-6 w-full max-w-[900px] justify-between z-10">
        <input
          class="name text-[16px] font-mono w-full h-[60px] bg-cyan-950/20 border-2 border-cyan-700 text-white placeholder-white p-4 outline-none transition-all focus:border-cyan-400 focus:bg-cyan-900/40 shadow-[4px_4px_0px_0px_rgba(6,182,212,0.3)]"
          type="text"
          placeholder="[ NOM ]"
          aria-label="Nom"
          name="nom"
          required/>
        <input
          class="email text-[16px] font-mono w-full h-[60px] bg-cyan-950/20 border-2 border-cyan-700 text-white placeholder-white p-4 outline-none transition-all focus:border-cyan-400 focus:bg-cyan-900/40 shadow-[4px_4px_0px_0px_rgba(6,182,212,0.3)]"
          type="email"
          placeholder="[ EMAIL ]"
          aria-label="Adresse email"
          name="email"
          required/>
      </div>
      <textarea
        class="message text-[16px] font-mono w-full max-w-[900px] h-[250px] bg-cyan-950/20 border-2 border-cyan-700 text-white placeholder-white p-6 resize-none outline-none transition-all focus:border-cyan-400 focus:bg-cyan-900/40 shadow-[4px_4px_0px_0px_rgba(6,182,212,0.3)] z-10"
        placeholder="[ VOTRE_MESSAGE ]"
        aria-label="Votre message"
        name="message"
        rows="5"
        required>
      </textarea>
      <button
        class="submit w-[220px] h-[60px] bg-cyan-950/40 text-cyan-400 font-mono font-bold text-lg border-2 border-cyan-500 shadow-[6px_6px_0px_0px_rgba(6,182,212,1)] hover:shadow-[3px_3px_0px_0px_rgba(6,182,212,1)] hover:translate-x-[3px] hover:translate-y-[3px] active:shadow-none active:translate-x-[6px] active:translate-y-[6px] transition-all duration-150 uppercase z-10"
        type="submit">
        [ ENVOYER ]
      </button>
    </form>
