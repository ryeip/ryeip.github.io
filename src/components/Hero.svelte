<script>
  import { onMount, createEventDispatcher } from 'svelte';
  import nameLogo from '../lib/svg/namelogo_outline.svg';
  import foursquareIcon from '../lib/svg/foursquare.svg?raw';

  const dispatch = createEventDispatcher();
  const baseImages = [
    '/images/thumbs/homepage/covidmigrate_header.png',
    '/images/thumbs/homepage/covidmigrate_scrolly.png',
    '/images/thumbs/homepage/csection_beeswarm.png',
    '/images/thumbs/homepage/csection_search.png',
    '/images/thumbs/homepage/datacenters_search.png',
    '/images/thumbs/homepage/ideologyquiz_ternary.png',
    '/images/thumbs/homepage/politicspull_bubbles.png',
    '/images/thumbs/homepage/politicspull_map2.png',
    '/images/thumbs/homepage/thedial_dial.png',
    '/images/thumbs/homepage/trumpbiden270_scrolly.png',
    '/images/thumbs/homepage/trumptweets_header.png',
    '/images/thumbs/homepage/usautos_colors.png',
    '/images/thumbs/homepage/usautos_scrolly.png',
    '/images/thumbs/homepage/youngcancer_intro.png',
    '/images/thumbs/homepage/flocktraffic.png',
    '/images/thumbs/homepage/datacenters26_intro.png',
    '/images/thumbs/homepage/mamdani1.png'
  ];
  const navLinks = [
    { label: 'work', page: 'projects' },
    { label: 'about', page: 'about' }
  ];

  function navigate(page) {
    dispatch('navigate', page);
  }
  const rolllist = [
    'Editing',
    'Data Visualization',
    'Design',
    'Writing',
    'Data Analysis',
    'Interactive Storytelling'
  ];
  const rwTime = 2.2; // seconds each word owns (includes its gap)
  const totalTime = rwTime * rolllist.length;

  let slides = [];
  let currentIndex = 0;
  const slideDuration = 5000;
  const slideOffsets = [-2, -1, 0, 1, 2];

  $: visibleSlides = slides.length
    ? slideOffsets.map(offset => ({
        image: slides[(currentIndex + offset + slides.length) % slides.length],
        offset
      }))
    : [];

  function shuffle(array) {
    const copy = [...array];
    for (let i = copy.length - 1; i > 0; i -= 1) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }
    return copy;
  }

  onMount(() => {
    slides = shuffle(baseImages);
    const autoplayId = setInterval(() => {
      currentIndex = (currentIndex + 1) % slides.length;
    }, slideDuration);

    return () => clearInterval(autoplayId);
  });
</script>

<section class="hero">
  <nav class="hero-nav">
    {#each navLinks as link}
      <button class="nav-link" on:click={() => navigate(link.page)}>
        <span class="icon" aria-hidden="true">{@html foursquareIcon}</span>
        <span class="label">{link.label}</span>
      </button>
    {/each}
  </nav>

  <div class="hero-content">
    <div class="name-mark">
      <img src={nameLogo} alt="Randy Yeip" loading="lazy" />
    </div>
    <div class="hero-intro">
      <slot name="intro" />
      <p>Decades of leadership in visualizations, data, design and innovative storytelling.</p>
    </div>
  </div>

  <div class="rollwords">
    <span class="rw-only">{rolllist.join(', ')}</span>
    <div class="roller" aria-hidden="true">
      {#each rolllist as rlword, index}
        <span
          class="rlword"
          style={`animation-delay: ${index * rwTime}s; animation-duration: ${totalTime}s;`}
        >
          {rlword}
        </span>
      {/each}
    </div>
  </div>

  <div class="herovis">
    {#if slides.length}
      <a
        class="swiper"
        href="/projects"
        on:click|preventDefault={() => navigate('projects')}
        aria-label="View projects"
      >
        {#each visibleSlides as { image, offset } (image)}
          <img
            src={image}
            alt=""
            class:focused={offset === 0}
            style:--offset={offset}
          />
        {/each}
      </a>
    {/if}
  </div>
</section>

<style>
  .hero {
    background: #f8f8f8;
    margin: 0 2vw;
    display: grid;
    grid-template-columns: minmax(320px, 0.9fr) minmax(280px, 1.1fr);
    grid-template-areas:
      "nav nav"
      "content visual"
      "roller visual";
    align-items: start;
    column-gap: clamp(16px, 2vw, 28px);
  }

  .hero-content {
    grid-area: content;
    width: min(520px, 100%);
    display: flex;
    flex-direction: column;
    gap: clamp(24px, 4vw, 24px);
  }

  .hero-intro {
    min-height: 3em;
  }

  .hero-intro p {
    font-family: 'Miller Text', 'Georgia', serif;
    font-style: italic;
    font-size: 1.1rem;
    line-height: 1.1;
    color:#0a0a0a;
  }

  .name-mark img {
    width: 100%;
    height: auto;
    display: block;
  }

  .rollwords {
    grid-area: roller;
    position: relative;
    width: min(520px, 100%);
    overflow: hidden;
    border-bottom: 1px solid #0a0a0a;
  }

  .roller {
    position: relative;
    height: 32px;
  }

  .rlword {
    position: absolute;
    left: 0;
    inset-block: 0;
    display: flex;
    align-items: center;
    font-family: 'Poynter Gothic Text', 'Helvetica Neue', Arial, sans-serif;
    font-weight: 700;
    font-size: 1rem;
    text-transform: uppercase;
    color: #9b1312;
    opacity: 0;
    transform: translateX(-24%);
    animation-name: roll;
    animation-timing-function: ease-in-out;
    animation-iteration-count: infinite;
    animation-fill-mode: both;
    will-change: transform, opacity;
  }

  @keyframes roll {
    0% {
      opacity: 0;
      transform: translateX(-50%);
    }
    4% {
      opacity: 1;
      transform: translateX(0);
    }
    12% {
      opacity: 1;
      transform: translateX(0);
    }
    14% {
      opacity: 0;
      transform: translateX(28%);
    }
    100% {
      opacity: 0;
      transform: translateX(18%);
    }
  }

  .rw-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
  }

  .hero-nav {
    grid-area: nav;
    display: flex;
    gap: 2rem;
    margin-top: 12px;
    margin-bottom: clamp(16px, 2vw, 28px);
  }

  .nav-link {
    background: none;
    border: none;
    padding: 0;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    color: #918f8f;
    transition: color 0.3s ease;
  }

  .nav-link:hover {
    color: #9b1312;
  }

  .nav-link .icon {
    display: inline-flex;
    width: 22px;
    height: 22px;
    color: #9b1312;
    transition: color 0.3s ease;
  }

  .nav-link:hover .icon {
    color: #0a0a0a;
  }

  .nav-link .icon :global(svg) {
    width: 22px;
    height: 24px;
    display: block;
    fill: currentColor;
  }

  .nav-link .icon :global(svg *) {
    fill: currentColor !important;
  }

  .nav-link .label {
    font-family: 'Miller Display', Georgia, serif;
    font-weight: 400;
    font-size: 2rem;
    letter-spacing: -.03em;
  }

  .herovis {
    grid-area: visual;
    align-self: stretch;
    display: flex;
    justify-content: center;
  }

  .swiper {
    --gap: clamp(4px, 0.7vw, 10px);
    --slide-width: calc(50% - var(--gap));
    position: relative;
    width: min(640px, 100%);
    overflow: hidden;
    border-radius: 4px;
    text-decoration: none;
    display: block;
  }

  .swiper img {
    position: absolute;
    box-sizing: border-box;
    top: 0;
    left: 50%;
    width: var(--slide-width);
    height: 100%;
    object-fit: cover;
    transform: translateX(calc(-50% + var(--offset) * (100% + var(--gap))));
    filter: grayscale(90%);
    border: 1px solid #ffffff;
    border-radius: 4px;
    transition: transform 600ms ease-in-out, filter 600ms ease-in-out;
  }

  .swiper img.focused {
    filter: grayscale(0%);
    border: 2px solid #918f8f;
    filter:drop-shadow(2px 1px 3px #918f8f);
  }

  @media (prefers-reduced-motion: reduce) {
    .swiper img {
      transition: none;
    }
  }

  @media (max-width: 760px) {
    .hero {
      grid-template-columns: minmax(0, 1fr);
      grid-template-areas:
        "nav"
        "content"
        "roller"
        "visual";
      padding-bottom: 28px;
    }

    .herovis {
      margin-top: 16px;
    }

    .swiper::before {
      content: '';
      display: block;
      width: var(--slide-width);
      aspect-ratio: 4 / 5;
    }
  }

  @media (max-width: 540px) {
    .rlword {
      font-size: 0.95rem;
    }
  }
</style>
