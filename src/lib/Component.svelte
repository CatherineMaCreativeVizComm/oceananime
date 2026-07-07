<svelte:options customElement={{ tag: "oceananime-wgc", shadow: "open" }} />

<script>
  import { onMount } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  gsap.registerPlugin(ScrollTrigger);

  let wrapperRef;

  onMount(() => {
    const clouds = wrapperRef.querySelectorAll(".cloud");
    const wave1 = wrapperRef.querySelector(".wave1");
    const wave2 = wrapperRef.querySelector(".wave2");
    const boat = wrapperRef.querySelector(".boat");
    const bg = wrapperRef.querySelector(".parallaxBg");
    const bg2 = wrapperRef.querySelector(".bg2");
    const bg3 = wrapperRef.querySelector(".bg3");
    const fishes = wrapperRef.querySelectorAll(".fish");
    const textBoxes = wrapperRef.querySelectorAll(".textBx");
    const seagull1 = wrapperRef.querySelector(".seagull1");
    const seagull2 = wrapperRef.querySelector(".seagull2");

    gsap.to(clouds, {
      x: "3vw",
      duration: () => 6 + Math.random() * 4,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
      stagger: { each: 1.5, from: "random" },
    });

    gsap.to(wave1, {
      y: 8,
      duration: 3,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
    });

    gsap.to(wave2, {
      y: 12,
      duration: 4,
      ease: "power1.inOut",
      repeat: -1,
      yoyo: true,
      delay: 1,
    });

    gsap.to(boat, {
      y: 10,
      rotation: 1,
      duration: 6,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
      transformOrigin: "bottom center",
    });

    gsap.to(bg2, {
      autoAlpha: 1,
      duration: 24,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
    });

    gsap.to(bg3, {
      autoAlpha: 1,
      duration: 30,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
      delay: 4.5,
    });

    gsap.to(bg, {
      y: "5%",
      ease: "none",
      scrollTrigger: {
        trigger: wrapperRef,
        start: "top top",
        end: "bottom bottom",
        scrub: true,
      },
    });

    fishes.forEach((fish) => {
      gsap.to(fish, {
        autoAlpha: () => 0.2 + Math.random() * 0.8,
        duration: () => 2 + Math.random() * 3,
        ease: "sine.inOut",
        repeat: -1,
        yoyo: true,
      });

      gsap.to(fish, {
        x: () => `+=${(Math.random() - 0.5) * 40}`,
        y: () => `+=${(Math.random() - 0.5) * 30}`,
        duration: () => 3 + Math.random() * 2,
        ease: "sine.inOut",
        repeat: -1,
        yoyo: true,
      });
    });

    textBoxes.forEach((box) => {
      gsap.fromTo(
        box,
        { y: 100 },
        {
          y: -100,
          ease: "none",
          scrollTrigger: {
            trigger: box,
            start: "top 90%",
            end: "bottom 10%",
            scrub: 1,
          },
        },
      );
    });

    gsap.set(seagull1, { x: "0", y: "70vh", scale: 1.5, rotation: 10 });
    gsap.to(seagull1, {
      x: "120vw",
      y: "50vh",
      scale: 0.15,
      duration: 80,
      ease: "none",
      repeat: -1,
    });
    gsap.to(seagull1, {
      yPercent: -50, 
      rotation: -10, 
      duration: 5,
      ease: "sine.inOut",
      yoyo: true,
      repeat: -1,
    });

    gsap.set(seagull2, { x: "0", y: "75vh", scale: 1.2, rotation: 10 });
    gsap.to(seagull2, {
      x: "120vw",
      y: "30vh",
      scale: 0.1,
      duration: 100,
      delay: 0,
      ease: "none",
      repeat: -1,
    });
    gsap.to(seagull2, {
      yPercent: -80,
      rotation: -10,
      duration: 5,
      delay: 5,
      ease: "sine.inOut",
      yoyo: true,
      repeat: -1,
    });
  });
</script>

<section class="wrapperCtn" bind:this={wrapperRef}>
  <div class="parallaxBg">
    <div class="prlBg bg1"></div>
    <div class="prlBg bg2"></div>
    <div class="prlBg bg3"></div>
  </div>

  <div class="imgWrapper">
    <div class="cloud cloud1"></div>
    <div class="cloud cloud2"></div>
    <div class="cloud cloud3"></div>
    
    <div class="seagulls">
      <div class="seagull seagull1"></div>
      <div class="seagull seagull2"></div>
    </div>

    <div class="waves">
      <div class="wave wave2"></div>
      <div class="boat"></div>
      <div class="wave wave1"></div>
    </div>

    <div class="fishes">
      <div class="fish fish1"></div>
      <div class="fish fish2"></div>
      <div class="fish fish3"></div>
      <div class="fish fish4"></div>
      <div class="fish fish5"></div>
      <div class="fish fish6"></div>
      <div class="fish fish7"></div>
      <div class="fish fish8"></div>
    </div>
  </div>

  <div class="content">
    <div class="textBx">Hundreds of years ago, Peruvian fishermen plying the coastline of South America in the eastern Pacific would notice a recurring pattern: every few years, their normally abundant catches of anchovies would dry up. </div>
    <div class="textBx">The culprit lurked beneath the surface, where a massive surge of abnormally warm, nutrient-poor water had caused these fish stocks to drop sharply.</div>
    <div class="textBx">Because this warming always peaked around December near Christmas, they named it El Nino (Spanish for “The Christ Child”). </div>
    <div class="textBx">Today, scientists know this natural phenomenon has existed for thousands of years, re-emerging every two to seven years and lasting up to a year. By warming the equatorial Pacific like a fever, El Nino unleashes a domino effect across the planet, reversing winds, altering air pressure, and shifting global rainfall. </div>
  </div>
</section>

<style>
  :global(html),
  :global(body) {
    overflow-x: hidden;
    overflow-y: auto !important;
    min-width: 290px;
    width: 100vw;
  }

  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Barlow Semi Condensed", sans-serif;
    /* font-weight: 100; */
    font-size: 14px;
  }

  .wrapperCtn {
    position: relative;
    width: 100%;
    height: 360vh;
    background-color: #153b65;
    overflow: hidden;
  }

  .parallaxBg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }

  .prlBg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    aspect-ratio: 5/9;
    background-size: 100% auto;
    background-position: top center;
    background-repeat: no-repeat;
  }

  .bg1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk1.webp");
    z-index: 3;
  }
  .bg2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk2.webp");
    z-index: 2;
    opacity: 0;
    visibility: hidden;
  }
  .bg3 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk3.webp");
    z-index: 1;
    opacity: 0;
    visibility: hidden;
  }

  .imgWrapper {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }

  .cloud {
    position: absolute;
    background-size: contain;
    background-repeat: no-repeat;
    top: 0;
    width: 100%;
  }
  .cloud1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud3.webp");
    aspect-ratio: 2/1;
    left: -10%;
    z-index: 5;
    background-position: top left;
  }
  .cloud2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud2.webp");
    aspect-ratio: 3/1;
    left: 0;
    z-index: 6;
    background-position: top center;
  }
  .cloud3 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud1.webp");
    aspect-ratio: 2/0.8;
    left: 0;
    z-index: 7;
    background-position: top right;
  }

  .wave,
  .boat {
    position: absolute;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: top center;
    width: 100%;
    background-position: top center;
    z-index: 7;
  }

  .wave1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/wave1.webp");
    aspect-ratio: 1/3;
  }
  .wave2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/wave2.webp");
    aspect-ratio: 5/11;
    background-size: 100% auto;
  }
  .boat {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/boat.webp");
    aspect-ratio: 1/3;
  }

  .fish {
    position: absolute;
    width: 100%;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: top center;
    z-index: 7;
    aspect-ratio: 8/3;
    bottom: 15vh;
  }
  .fish1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish1.webp");
  }
  .fish2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish2.webp");
  }
  .fish3 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish3.webp");
  }
  .fish4 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish4.webp");
  }
  .fish5 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish5.webp");
  }
  .fish6 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish6.webp");
  }
  .fish7 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish7.webp");
  }
  .fish8 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish8.webp");
  }

  .seagull {
    position: absolute;
    width: 50px; 
    height: 35px;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
    z-index: 5; 
  }
  
  .seagull1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/sg1.png"); 
  }
  .seagull2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/sg2.png"); 
  }

  .content {
    position: absolute;
    top: 140vh;
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 30vh;
    align-items: center;
    pointer-events: none;
    z-index: 10;
  }

  .textBx {
    background: #1b4674;
    border-radius: 0.5rem; 
    width: 60%;
    max-width: 300px;
    padding: 6px 12px;
    color: #fff;
    box-shadow: 0px 0px 6px 2px rgba(0, 0, 0, 0.2); 
  }

  @media (max-width: 1200px) {
    .wrapperCtn{
      height: 200vh;
    }
    .content{
      top: 70vh;
    }
  }

  @media (max-width: 640px) {
    .wrapperCtn{
      height: 160vh;
    }
    .content{
      top: 50vh;
      gap: 18vh;
    }
  }
</style>