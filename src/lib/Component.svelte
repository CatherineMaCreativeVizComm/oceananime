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
    const textBoxes = wrapperRef.querySelectorAll(".textBx");

    gsap.to(clouds, {
      x: "3vw",
      duration: () => 6 + Math.random() * 4,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
      stagger: {
        each: 1.5,
        from: "random",
      },
    });

    gsap.to(wave1, {
      y: 15,
      duration: 3,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
    });
    gsap.to(wave2, {
      y: 10,
      duration: 4,
      ease: "power1.inOut",
      repeat: -1,
      yoyo: true,
      delay: 0.5,
    });
    gsap.to(boat, {
      y: 15,
      duration: 3,
      ease: "sine.inOut",
      repeat: -1,
      yoyo: true,
    });

    gsap.to(bg, {
      y: "20%",
      ease: "none",
      scrollTrigger: {
        trigger: wrapperRef,
        start: "top top",
        end: "bottom bottom",
        scrub: true,
      },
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
  });
</script>

<section class="wrapperCtn" bind:this={wrapperRef}>
  <div class="parallaxBg"></div>

  <div class="imgWrapper">
    <div class="imglayer cloud cloud1"></div>
    <div class="imglayer cloud cloud2"></div>
    <div class="imglayer cloud cloud3"></div>

    <div class="waves">
      <div class="imglayer wave wave2"></div>
      <div class="imglayer boat"></div>
      <div class="imglayer wave wave1"></div>
    </div>
  </div>

  <div class="content">
    <div class="textBx">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ut
      hendrerit dolor. Praesent est est, mollis vitae laoreet eu, congue vel
      erat.
    </div>
    <div class="textBx">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ut
      hendrerit dolor. Praesent est est, mollis vitae laoreet eu, congue vel
      erat.
    </div>
    <div class="textBx">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ut
      hendrerit dolor. Praesent est est, mollis vitae laoreet eu, congue vel
      erat.
    </div>
  </div>
</section>

<style>
  :global(html),
  :global(body) {
    overflow-x: hidden;
    overflow-y: auto !important;
    padding: 0;
    min-width: 290px;
    width: 100vw;
    overflow-x: hidden;
  }
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Barlow Semi Condensed", sans-serif;
    font-weight: 100;
    font-size: 12px;
  }

  .wrapperCtn {
    position: relative;
    width: 100%;
    min-height: 200vh;
    background-color: #153b65;
  }

  .parallaxBg {
    position: absolute;
    left: 0;
    width: 100%;
    aspect-ratio: 1/1;
    z-index: 0;
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/bk1.png");
    background-size: cover;
    background-position: center center;
    background-repeat: no-repeat;
    pointer-events: none;
  }

  .imgWrapper {
    position: relative;
    width: 100%;
    height: 200vh;
    z-index: 1;
    overflow: hidden;
  }

  .content {
    position: absolute;
    top: 80vh;
    left: 0;
    width: 100%;
    height: 180vh;
    z-index: 2;
    display: flex;
    flex-direction: column;
    justify-content: space-evenly;
    align-items: center;
    pointer-events: none; 
  }

  .imglayer {
    position: absolute;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: top center;
  }

  .cloud1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud3.png");
    top: 0;
    left: -10%;
    width: 70%;
    aspect-ratio: 3/2;
  }
  .cloud2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud2.png");
    top: 0;
    left: 25%;
    width: 90%;
    aspect-ratio: 3/2;
  }
  .cloud3 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/cloud1.png");
    top: 0;
    right: -10%;
    width: 70%;
    aspect-ratio: 3/2;
  }

  .waves {
    position: absolute;
    left: 0;
    width: 100%;
    top: 80vh; 
  }

  .wave {
    width: 100%;
    left: 0;
    top: 0;
  }

  .wave1 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/wave1.png");
    z-index: 2;
    aspect-ratio: 3/1;
  }

  .wave2 {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/wave2.png");
    z-index: 1;
    aspect-ratio: 3/5;
  }

  .boat {
    background-image: url("https://multimedia.scmp.com/infographics/news/world/article/3356851/el_nino_la_nina/images/boat.png");
    left: 50%;
    transform: translateX(-50%);
    width: 30%;
    aspect-ratio: 3/2;
    top: -10vw; 
    z-index: 1;
  }

  .textBx {
    background: rgba(255, 255, 255, 0.85);
    border-radius: 12px;
    width: 60%;
    max-width: 300px;
    pointer-events: auto;
  }
</style>