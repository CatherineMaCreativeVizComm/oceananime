<svelte:options customElement={{ tag: "oceananime-wgc", shadow: "open" }} />

<script>
  import { onMount, onDestroy } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  gsap.registerPlugin(ScrollTrigger);

  let wrapperRef;
  let mm;

  onMount(() => {
    mm = gsap.matchMedia();
    mm.add(
      {
        isDesktop: "(min-width: 769px)",
        isMobile: "(max-width: 768px)",
      },
      (context) => {
        let { isDesktop, isMobile } = context.conditions;
        gsap.to(".cloud", {
          x: () => `${(Math.random() - 0.5) * (isMobile ? 15 : 10)}vw`,
          duration: 9, 
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
          repeatRefresh: true, 
        });

        gsap.to(".wave1", {
          y: isMobile ? 5 : 10,
          duration: 5,
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
        });

        gsap.to(".wave2", {
          y: isMobile ? 8 : 10,
          duration: 5,
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
        });

        gsap.to(".boat", {
          y: isMobile ? 6 : 9,
          duration: 5,
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
        });

        gsap.fromTo(
          ".boat",
          { rotation: -1 },
          {
            rotation: 1,
            duration: 2.5,
            ease: "sine.inOut",
            repeat: -1,
            yoyo: true,
            transformOrigin: "center center",
          },
        );

        gsap.to(".net", {
          y: isMobile ? 6 : 9,
          duration: 5,
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
        });

        gsap.fromTo(
          ".net",
          { rotation: -1 },
          {
            rotation: 1,
            duration: 2.5,
            ease: "sine.inOut",
            repeat: -1,
            delay: 0.5,
            yoyo: true,
            transformOrigin: "center center",
          },
        );

        gsap.fromTo(
          ".sun",
          { "--outer-alpha": 0 },
          {
            "--outer-alpha": 1,
            duration: 10,
            ease: "sine.inOut",
            repeat: -1,
            yoyo: true,
          },
        );

        gsap.to(".bg2", {
          autoAlpha: 1,
          duration: 24,
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
        });

        gsap.to(".bg3", {
          autoAlpha: 1,
          duration: 30,
          ease: "sine.inOut",
          repeat: -1,
          yoyo: true,
          delay: 4.5,
        });

        gsap.to(".parallaxBg", {
          y: "10%",
          ease: "sine.inOut",
          scrollTrigger: {
            trigger: wrapperRef,
            start: "top top",
            end: "bottom bottom",
            scrub: true,
          },
        });

        const fishes = gsap.utils.toArray(".fish");
        fishes.forEach((fish) => {
          gsap.to(fish, {
            autoAlpha: () => 0.05 + Math.random() * 0.8,
            duration: () => 1 + Math.random(),
            ease: "sine.inOut",
            repeat: -1,
            yoyo: true,
          });

          gsap.to(fish, {
            x: () => `+=${(Math.random() - 0.5) * (isMobile ? 100 : 150)}`,
            y: () => `+=${(Math.random() - 0.5) * (isMobile ? 20 : 40)}`,
            duration: () => 3 + Math.random() * 2,
            ease: "sine.inOut",
            repeat: -1,
            yoyo: true,
          });
        });

        const textBoxes = gsap.utils.toArray(".textBx");
        textBoxes.forEach((box) => {
          gsap.fromTo(
            box,
            { y: isMobile ? 50 : 100 },
            {
              y: isMobile ? -50 : -100,
              ease: "none",
              scrollTrigger: {
                trigger: box,
                start: "top 95%",
                end: "bottom 5%",
                scrub: 1,
              },
            },
          );
        });

        const seagulls = [".seagull1", ".seagull2", ".seagull3"];
        const gullScale = isMobile ? 0.6 : 1.2;

        seagulls.forEach((sg) => {
          gsap.killTweensOf(sg);

          function fly() {
            const isLeftToRight = (sg === ".seagull1" || sg === ".seagull3");
            const direction = isLeftToRight ? 1 : -1;
            
            const startX = isLeftToRight ? (Math.random() * 20) : (80 + Math.random() * 20);
            const endX = startX + (direction * (60 + Math.random() * 30)); 
            
            const startY = 70;
            const endY = 40 + (Math.random() * 10 - 5); 

            const mildRotation = isLeftToRight ? (25 + Math.random() * 10) : -(25 + Math.random() * 10);
            const flightDuration = 8 + Math.random() * 5;

            const tl = gsap.timeline({
              onComplete: fly
            });

            tl.set(sg, {
              x: `${startX}vw`,
              y: `${startY}vh`,
              rotation: mildRotation,
              // autoAlpha: 0, 
              scale: gullScale, 
              transformOrigin: "center center",
            });

            tl.to(sg, {
              x: `${endX}vw`,
              y: `${endY}vh`,
              scale: 0,
              duration: flightDuration,
              ease: "none", 
            }, 0); 

            // tl.to(sg, {
            //   autoAlpha: 1,
            //   duration: flightDuration * 0.2,
            //   ease: "power1.inOut"
            // }, 0);

            // tl.to(sg, {
            //   autoAlpha: 0,
            //   duration: flightDuration * 0.2,
            //   ease: "power1.inOut"
            // }, flightDuration * 0.8);
          }

          fly();
        });
      },
      wrapperRef,
    );
  });

  onDestroy(() => {
    if (mm) mm.revert();
  });
</script>

<section class="wrapperCtn" bind:this={wrapperRef}>
  <div class="parallaxBg">
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk2.webp"
      class="prlBg bg2"
      alt="Background 2"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk3.webp"
      class="prlBg bg3"
      alt="Background 3"
    />
  </div>

  <div class="clouds">
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud1.webp"
      class="cloud cloud1"
      alt="Cloud 1"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud2.webp"
      class="cloud cloud2"
      alt="Cloud 2"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud3.webp"
      class="cloud cloud3"
      alt="Cloud 3"
    />
  </div>

  <div class="seagulls">
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/sg1.png"
      class="seagull seagull1"
      alt="Seagull 1"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/sg2.png"
      class="seagull seagull2"
      alt="Seagull 2"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/sg3.png"
      class="seagull seagull3"
      alt="Seagull 3"
    />
  </div>

  <div class="waves">
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk1.webp"
      class="wave wave3"
      alt="Background 1"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/wave2.png"
      class="wave wave2"
      alt="Wave 2"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/sun.png"
      class="sun"
      alt="Sun"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/boat.png"
      class="boat"
      alt="Boat"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/net.png"
      class="net"
      alt="Net"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/wave1.png"
      class="wave wave1"
      alt="Wave 1"
    />
  </div>

  <div class="fishes">
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish8.webp"
      class="fish fish1"
      alt="Fish 1"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish2.webp"
      class="fish fish2"
      alt="Fish 2"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish3.webp"
      class="fish fish3"
      alt="Fish 3"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish4.webp"
      class="fish fish4"
      alt="Fish 4"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish5.webp"
      class="fish fish5"
      alt="Fish 5"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish6.webp"
      class="fish fish6"
      alt="Fish 6"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish7.webp"
      class="fish fish7"
      alt="Fish 7"
    />
    <img
      src="https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/fish1.webp"
      class="fish fish1"
      alt="Fish 8"
    />
  </div>

  <div class="content">
    <div class="textBx">
      For centuries, Peruvian fishermen plying the coastline of South America in
      the eastern Pacific have been confronted with a recurring problem: every
      few years, their normally abundant catches of anchovies would dry up.
    </div>
    <div class="textBx">
      The culprit lurked beneath, where a massive surge of abnormally warm,
      nutrient-poor water had caused these fish stocks to drop sharply.
      Because this warming always peaked around December near Christmas, they
      called it El Nino (Spanish for “The Christ Child”).
    </div>
    <div class="textBx">
      Today, that name refers to the warm phase of a massive Pacific climate
      oscillation that re-emerges every two to seven years and lasts up to a
      year. By warming the equatorial Pacific like a fever, El Nino unleashes a
      domino effect with consequences for weather around the globe.
    </div>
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
    font-size: 1.2rem;
  }

  .wrapperCtn {
    position: relative;
    width: 100%;
    height: 100%;
    min-height: 220vh;
    background-color: #153b65;
    overflow: hidden;
  }

  .prlBg,
  .cloud,
  .seagull,
  .wave,
  .boat,
  .net,
  .fish,
  .textBx,
  .parallaxBg,
  .sun {
    will-change: transform, opacity;
    transform: translateZ(0);
    backface-visibility: hidden;
  }

  .parallaxBg {
    position: absolute;
    left: 0;
    width: 100%;
    pointer-events: none;
  }

  .prlBg {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    object-fit: contain;
    object-position: top center;
  }

  .bg2 {
    z-index: 2;
    opacity: 0;
    visibility: hidden;
  }
  .bg3 {
    z-index: 1;
    opacity: 0;
    visibility: hidden;
  }

  .cloud {
    position: absolute;
    top: 0;
    width: 90%;
    object-fit: contain;
  }
  .cloud1 {
    left: -10%;
    z-index: 7;
    object-position: top left;
  }
  .cloud2 {
    left: 5%;
    z-index: 6;
    object-position: top center;
  }
  .cloud3 {
    left: 20%;
    z-index: 5;
    object-position: top right;
  }

  .waves {
    position: relative;
    width: 100vw;
    left: 50%;
    transform: translateX(-50%);
    z-index: 7;
    top: 45vh; 
  }

  .wave2{
    position: relative;
    width: 100%;
    object-fit: contain;
    object-position: top center;
  }

  .wave1,
  .wave3,
  .boat,
  .net {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: contain;
    object-position: top center;
  }

  .wave3 {
    height: unset;
  }

  .sun {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: contain;
    object-position: top center;
    --outer-alpha: 0;
    -webkit-mask-image: radial-gradient(
      circle,
      rgba(0, 0, 0, 1) 20%,
      rgba(0, 0, 0, var(--outer-alpha)) 40%,
      rgba(0, 0, 0, var(--outer-alpha)) 100%
    );
    mask-image: radial-gradient(
      circle,
      rgba(0, 0, 0, 1) 20%,
      rgba(0, 0, 0, var(--outer-alpha)) 40%,
      rgba(0, 0, 0, var(--outer-alpha)) 100%
    );
  }

  .fishes {
    position: relative;
    top: 66vh; 
    left: 50%;
    transform: translateX(-50%);
    z-index: 9;
  }

  .fish {
    position: absolute;
    width: 100%;
    object-fit: contain;
    object-position: top center;
  }

  .seagulls{
    position: relative;
    top: 0;
    left: 0;
  }

  .seagull {
    position: absolute;
    width: 50px;
    height: auto;
    object-fit: contain;
    object-position: center;
    z-index: 9;
  }

  .content {
    position: absolute;
    top: 100vh;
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
    max-width: 400px;
    padding: 12px 16px;
    color: #fff;
    box-shadow: 0px 0px 6px 2px rgba(0, 0, 0, 0.2);
  }

  @media (min-width: 1920px) {
    .wrapperCtn {
      min-height: 240vh; 
    }
  }

  @media (max-width: 1200px) {
    .wrapperCtn {
      min-height: 160vh; 
    }
    .cloud {
      width: 140%;
    }
    .cloud1 {
      left: -20%;
    }
    .cloud2 {
      left: 0%;
    }
    .cloud3 {
      left: 0%;
    }
    .fish {
      width: 120%;
    }
    .content {
      top: 75vh;
      gap: 20vh;
    }
  }

  @media (max-width: 580px) {
    .wrapperCtn {
      min-height: 140vh; 
    }
    .waves {
      top: 30vh; 
      width: 150vw;
    }
    .fishes {
      top: 50vh; 
    }
    .content {
      top: 65vh;
      gap: 15vh;
    }
    .textBx {
      width: 90%;
      max-width: 600px;
    }
    .seagulls{
      top: -30vh;
    }
  }
</style>