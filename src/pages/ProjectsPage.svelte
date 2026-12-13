<script>
  import { createEventDispatcher } from 'svelte';
  import Header from '../components/Header.svelte';
  import Footer from '../components/Footer.svelte';

  const dispatch = createEventDispatcher();

  function handleNavigate(page) {
    dispatch('navigate', page);
  }

  let expandedId = null;
  let slideIndex = {};

  function toggleExpand(id) {
    expandedId = expandedId === id ? null : id;
  }

  const projects = [
    {
      id: 1,
      title: 'Mayor Mamdani’s summer events',
      description: 'Our reporter tracked all of New York Mayor Zohran Mamdani’s public events during the summer of 2026. We highlighted those that took him to community outreach events in all five boroughs. Map points are linked to the mayor’s social media posts from those events, and users can explore the map at the end.',
      publication: 'For Business Insider',
      preview: '/images/thumbs/mamdani1.png',
      images: [
        '/images/thumbs/swipers/mamdani1.mp4',
        '/images/thumbs/swipers/mamdani2.mp4'
      ],
      tags: ['data viz', 'interactive', 'data analysis'],
      link: 'https://www.businessinsider.com/zohran-mamdani-nyc-mayor-schedule-public-calendar-leadership-style-2026-10?gift-id=VupDJclRPUwMcHR6YGrUyA'
    }, 
    {
      id: 2,
      title: 'License-plate camera misreads',
      description: 'Through a FOIA request, our reporter obtained records that revealed widespread misreads by Flock license-plate cameras in Roseville, Calif. This package included an animated illustration of how license plates are flagged and the error rate on those alerts, as well as a scrolly explainer on how misreads occur.',
      publication: 'For Business Insider',
      preview: '/images/thumbs/flockcameras.png',
      images: [
        '/images/thumbs/swipers/flocktraffic.mp4',
        '/images/thumbs/swipers/flockplate.mp4'
      ],
      tags: ['data viz', 'interactive', 'editing'],
      link: 'https://www.businessinsider.com/flock-camera-misread-license-plate-reader-california-roseville-police-2026-7?gift-id=KwBJuf0_9YF11x5x_ArYmQ'
    }, 
    {
      id: 3,
      title: 'U.S. data center locations (2026)',
      description: 'This was an update to our earlier analysis and showed the rapid growth of data-center infrastructure over just one year. We opened with a scrolly video header to zoom into one of the largest such data centers in a place that was once farmland. Additional graphics break down our findings step by step. And our updated <a href="https://www.businessinsider.com/ai-data-center-near-me-location-tracker-2026-6?gift-id=JL9pmPmudeljz_BjIR3_FA">searchable map</a> allows users to enter a location—street address, city, county, ZIP Code, or state—to find nearby data centers.',
      publication: 'For Business Insider',
      preview: '/images/thumbs/datacenters26.png',
      images: [
        '/images/thumbs/swipers/datacenters26_intro.mp4',
        '/images/thumbs/swipers/datacenters26_scrollymap.mp4',
        '/images/thumbs/swipers/datacenters26_maptransition.mp4',
        '/images/thumbs/swipers/datacenters26_poweruse.mp4',
        '/images/thumbs/swipers/datacenters26_search.png'
      ],
      tags: ['design', 'interactive', 'editing', 'data viz'],
      link: 'https://www.businessinsider.com/us-ai-data-center-power-electricity-use-consumption-2026-6?gift-id=eJurV4K9LstBobknon9UfA'
    }, 
    {
      id: 4,
      title: 'Hospital C-section rates',
      description: 'Neighboring hospitals can have wildly different C-section rates. Working with a reporter who built a database of over 1,700 hospitals from 29 states and Washington, D.C., I sought to convey her key findings. Components included: a combo violin/beeswarm plot illustrating the wide range of C-section rates nationwide and within states; a scrolly map that highlighted specific examples and led readers through the scale of our data analysis; and a searchable map. Selecting a hospital in the searchable map filtered the table to display that hospital’s rates along with the rates for the nearest hospital and other nearby hospitals.',
      awards: 'Finalist, 2025 ASME National Magazine Awards (Service Journalism)',
      publication: 'For Business Insider',
      preview: '/images/thumbs/CSections.png',
      images: [
        '/images/thumbs/swipers/csection_beeswarm.mp4',
        '/images/thumbs/swipers/csection_scrollymap.mp4',
        '/images/thumbs/swipers/csection_search.png'
      ],
      tags: ['data viz', 'interactive', 'editing', 'design'],
      link: 'https://www.businessinsider.com/c-section-hospital-rates-differences-data-analysis-2025-12?gift-id=u1vIEupt3sWlfemwkNDYqg'
    },
    {
      id: 5,
      title: 'The cost of young cancer',
      description: 'For the launch of a series on the impact of cancer on young adults, I oversaw the design and development of an animated introduction that set the stage for the series by featuring the 40 patients our reporters spoke to. Separately, we developed flexible content modules that could be embedded throughout the series to highlight key statistics and amplify the voices of subjects.',
      awards: 'First place, National Headliner Awards',
      publication: 'For Business Insider',
      preview: '/images/thumbs/YoungCancer.png',
      images: [
        '/images/thumbs/swipers/youngcancer_intro.mp4',
        '/images/thumbs/swipers/youngcancer_modules.png'
      ],
      tags: ['design', 'editing', 'interactive'],
      link: 'https://www.businessinsider.com/true-cost-young-colon-cancer-crisis-2025-10?gift-id=dmodwc-Ij6psYZVlnDJj1A'
    },
    {
      id: 6,
      title: 'U.S. data center locations (2025)',
      description: 'A multi-part investigation, this project represented the most comprehensive analysis of data center locations in the U.S. I oversaw the design and development of several graphic and design components, including: a consistent animated header treatment; multiple maps showing data center locations, energy usage and water scarcity; and <a href="https://www.businessinsider.com/data-center-locations-us-map-ai-boom-2025-9?gift-id=UEUTEONFN1QQR3Q-ERoerA">a searchable tool</a> that allowed users to explore data centers near them.',
      awards: ['Winner, 2025 George Polk Award (Environmental Reporting)',
               'Finalist, Innovation in Journalism, Poynter Institute',
              'Honorable mention, SABEW Best in Business Awards (Data Journalism)'],
      publication: 'For Business Insider',
      preview: '/images/thumbs/DataCenters.png',
      images: [
        '/images/thumbs/swipers/datacenters_intro.mp4',
        '/images/thumbs/swipers/datacenters_scrolly.mp4',
        '/images/thumbs/swipers/datacenters_table.mp4',
        '/images/thumbs/swipers/datacenters_search.png'
      ],
      tags: ['design', 'interactive', 'editing', 'data viz'],
      link: 'https://www.businessinsider.com/ai-data-center-cost-2025-6?gift-id=eWRZx8iVIEXx1qeMqpViOw'
    },
     {
      id: 7,
      title: 'United States of automobiles',
      description: 'This innovative use of used-car listings data explores the most uniquely popular car models across different regions of the United States. I worked with the data analyst to scrub and clean the data, and oversaw the design and development of multiple graphics components. The series features multiple maps, allowing readers to: 1) search locations to find the most uniquely popular car models in their area; and 2) look up a car model to see where in the U.S. it is most popular. We also developed a dynamic visualization that illustrates the evolution of car colors over time.',
      publication: 'For Business Insider',
      preview: '/images/thumbs/USAutos.png',
      images: [
        '/images/thumbs/swipers/usautos_carsearch.png',
        '/images/thumbs/swipers/usautos_scrolly.mp4',
        '/images/thumbs/swipers/usautos_citysearch.png',
        '/images/thumbs/swipers/usautos_colors.mp4'
      ],
      tags: ['design', 'interactive', 'editing', 'data viz', 'data analysis'],
      link: 'https://www.businessinsider.com/united-states-car-models-interactive-guide-politics-color-brand-location-2024-10?gift-id=T24GMeE_O2nhFjR3-0fa5w'
    },
    {
    id: 8,
    title: 'The swing-states dial',
    description: 'This project sought to explain how shifts among various demographic groups might affect the outcome of the 2024 election. The dial let users see how turnout and vote choice among each group could alter the election result. I compiled the data, did the analysis, contributed to the writing and oversaw the design and development of the interactive graphic. Using the latest estimates of voter turnout and preferences, the dial correctly predicted the winner in all seven swing states.',
    publication: 'For The Wall Street Journal',
    preview: '/images/thumbs/TheDial.png',
    images: [
    '/images/thumbs/swipers/thedial_votesplit.png',
    '/images/thumbs/swipers/thedial_dial.mp4',
    '/images/thumbs/swipers/thedial_turnout.png'
    ],
    tags: ['data analysis', 'data viz', 'interactive', 'writing', 'editing'],
    link: 'https://www.wsj.com/politics/elections/election-dial-battleground-states-trump-biden-224ad0e6?st=tpchsc&reflink=desktopwebshare_permalink'
    },
    {
    id: 9,
    title: 'What type of voter are you?',
    description: 'Working with NORC at the University of Chicago, WSJ commissioned a nationwide poll. From the results, NORC created left-right indexes for views on economic issues, social issues and faith in civic institutions. The combination of scores revealed five distinct political groups. We developed an interactive quiz that helped users identify their own political ideology based on a sample set of questions. I contributed extensive data analysis to translate NORC’s raw data into more accessible findings for our team. I oversaw the design and development of the interactive quiz and the visualizations, which included a ternary plot that positioned users within the ideological space based on their answers.',
    publication: 'For The Wall Street Journal',
    preview: '/images/thumbs/IdeologyQuiz.png',
    images: [
    '/images/thumbs/swipers/ideologyquiz_questions.png',
    '/images/thumbs/swipers/ideologyquiz_transition.mp4',
    '/images/thumbs/swipers/ideologyquiz_ternary.mp4'
    ],
    tags: ['data analysis', 'data viz', 'writing', 'interactive', 'editing'],
    link: 'https://www.wsj.com/politics/elections/election-2024-quiz-poll-ideology-7533f46b?st=eWXQMR&reflink=desktopwebshare_permalink'
    },
    {
    id: 10,
    title: 'How Covid migrated across America',
    description: 'After nearly two years of tracking data on the Covid-19 pandemic, I wanted to visualize the seasonal geographic patterns we observed. I did this by calculating a "center of gravity" for cases: creating a weighted average of latitude and longitude for confirmed cases each month. The result illustrated how cases spiked in southern states during the warmer months and in northern states during the colder months—in both cases, seasons when people were more likely to gather indoors. I conducted the data analysis, wrote the story and created the graphics.',
    publication: 'For The Wall Street Journal',
    preview: '/images/thumbs/CovidMigrate.png',
    images: [
    '/images/thumbs/swipers/covidmigrate_header.gif',
    '/images/thumbs/swipers/covidmigrate_scrolly.mp4'
    ],
    tags: ['data analysis', 'writing', 'data viz', 'interactive'],
    link: 'https://www.wsj.com/health/healthcare/how-covid-19-has-migrated-across-america-11640148514?st=R1K3zT&reflink=desktopwebshare_permalink' 
    },
    {
    id: 11,
    title: 'Path to 270 electoral votes',
    description: 'This project sought to illustrate how the outcome of the presidential election in just a few states can broaden or narrow a candidate’s path to victory. For instance, once the Associated Press called Arizona, Wisconsin and Michigan for Joe Biden, our interactive showed Donald Trump couldn’t win without sweeping Pennsylvania, Georgia, North Carolina and Nevada. I designed the graphic, oversaw the development of the interactive and wrote the copy. We launched the graphic two weeks before the election and featured a live-updating version on election night that reflected the latest state results as they were called. It was one of the most popular features on election night, with nearly 2 million page views.',
    publication: 'For The Wall Street Journal',
    preview: '/images/thumbs/TrumpBiden270.png',
    images: [
    '/images/thumbs/swipers/trumpbiden270_scrolly.mp4',
    '/images/thumbs/swipers/trumpbiden270_live.png'
    ],
    tags: ['data viz', 'interactive', 'writing', 'editing'],
    link: 'https://www.wsj.com/graphics/how-trump-and-biden-can-each-get-to-270/?reflink=desktopwebshare_twitter'
    },
    {
    id: 12,
    title: 'Political polarization',
    description: 'This project sought to step back from the immediate results of the 2020 election and explore the broader trends of political polarization in America over several decades. Over the course of several months leading up to the election, I compiled data and conducted extensive analysis to identify the most striking patterns that illustrate the divisions in the country. I oversaw the design and development of multiple interactive graphics and wrote the copy.',
    publication: 'For The Wall Street Journal',
    preview: '/images/thumbs/PoliticsPull.png',
    images: [
    '/images/thumbs/swipers/politicspull_map1.mp4',
    '/images/thumbs/swipers/politicspull_map2.mp4',
    '/images/thumbs/swipers/politicspull_bubbles.mp4'
    ],
    tags: ['data analysis', 'data viz', 'interactive', 'writing', 'editing'],
    link: 'https://www.wsj.com/graphics/polarized-presidential-elections/?&reflink=desktopwebshare_twitter'
    },
    {
    id: 13,
    title: 'President Trump’s tweets',

    description: 'To mark President Donald Trump’s first year in office, I examined his Twitter activity. Trump’s use of social media was a hallmark of his presidency, and the informal nature of his tweets was a departure from precedent. I  analyzed more than 2,300 tweets to identify patterns in timing and content. I conducted the data analysis, wrote the story and created multiple graphics components.',
    publication: 'For The Wall Street Journal',
    preview: '/images/thumbs/TrumpTweets.png',
    images: [
    '/images/thumbs/swipers/trumptweets_header.png',
    '/images/thumbs/swipers/trumptweets_topics.png'
    ],
    tags: ['data analysis', 'writing', 'data viz'],
    link: 'https://www.wsj.com/articles/trump-takes-to-twitter-like-clockwork-1516357800?st=mZzSwE&reflink=desktopwebshare_permalink'
    },
    {
    id: 14,
    title: 'Newsroom charting tool',

    description: 'Using Datawrapper\'s API, I developed a web application with a simplified interface for newsroom staff to create basic charts quickly. The tool can accept a Google Sheets URL, a CSV file or copy-pasted data. The chart types offered are context aware, limiting options for non-time-series data. Line charts scale automatically based on the data range. The tool also used an OpenAI API to offer auto-generated alt text.',
    publication: 'For Business Insider',
    preview: '/images/thumbs/axis1.png',
    images: [
    '/images/thumbs/swipers/axis1.png',
    '/images/thumbs/swipers/axis1.mp4',
    '/images/thumbs/swipers/axis2.mp4'
    ],
    tags: ['interactive', 'design', 'data viz'],
    },
    {
    id: 15,
    title: 'No-code ai2html processing',

    description: 'Business Insider\'s previous ai2html workflow still required opening VS Code to complete the processing of ai2html files. I developed a desktop application to provide a no-code solution. I modified the ai2html script to package a zip file of all the assets, including the Svelte file. The app checks AWS credentials and allows the user to build and preview the package. It then uploads the package to the designated S3 bucket and returns the embed code for publishing.',
    publication: 'For Business Insider',
    preview: '/images/thumbs/folio1.png',
    images: [
    '/images/thumbs/swipers/folio1.png',
    '/images/thumbs/swipers/folio1.mp4',
    '/images/thumbs/swipers/folio2.mp4'
    ],
    tags: ['interactive', 'design', 'data viz'],
    }
  ];

  const getImages = (project) => {
    if (project.images && project.images.length) return project.images;
    return project.preview ? [project.preview] : [];
  };

  const isVideo = (src = '') => src.toLowerCase().endsWith('.mp4');

  slideIndex = projects.reduce((acc, project) => {
    acc[project.id] = 0;
    return acc;
  }, {});

  function nextImage(id) {
    const project = projects.find((p) => p.id === id);
    const imgs = getImages(project);
    if (!imgs.length) return;
    const current = slideIndex[id] ?? 0;
    slideIndex = { ...slideIndex, [id]: (current + 1) % imgs.length };
  }

  function prevImage(id) {
    const project = projects.find((p) => p.id === id);
    const imgs = getImages(project);
    if (!imgs.length) return;
    const current = slideIndex[id] ?? 0;
    slideIndex = { ...slideIndex, [id]: (current - 1 + imgs.length) % imgs.length };
  }
</script>

<Header currentPage="projects" on:navigate={(e) => handleNavigate(e.detail)} />
<main>
  <section class="projects">
    <div class="container">
      <h1>Selected work</h1>
          <p>
      This is a small sample of projects I have worked on over the years. Some were solo efforts; others involved collaboration with reporters and developers. My roles have included data analysis, data visualization, interactive development, design, writing and editing.
    </p>
      <div class="projects-grid">
        {#each projects as project (project.id)}
          <div class="project-card" class:expanded={expandedId === project.id}>
            <h3>{project.title}</h3>
            <div
              class="project-media"
              role="button"
              tabindex="0"
              aria-label="Toggle project details"
              on:click={() => toggleExpand(project.id)}
              on:keydown={(event) => {
                if (event.key === 'Enter' || event.key === ' ') {
                  event.preventDefault();
                  toggleExpand(project.id);
                }
              }}
            >
              {#if expandedId === project.id}
                <div class="project-swiper" aria-live="polite">
                  <button
                    type="button"
                    class="slide-btn prev"
                    on:click|stopPropagation={() => prevImage(project.id)}
                    aria-label="Previous image"
                  >
                    <svg class="chevron" viewBox="0 0 24 24" width="48" height="48">
                      <polyline class="outline" points="9 18 15 12 9 6"></polyline>
                      <polyline class="main" points="9 18 15 12 9 6"></polyline>
                    </svg>
                  </button>
                  {#if getImages(project).length}
                    {@const currentMedia = getImages(project)[slideIndex[project.id] ?? 0]}
                    {#key currentMedia}
                      {#if isVideo(currentMedia)}
                        <video
                          src={currentMedia}
                          class="project-slide"
                          autoplay
                          loop
                          muted
                          playsinline
                          preload="metadata"
                          aria-label={project.title}
                        ></video>
                      {:else}
                        <img
                          src={currentMedia}
                          alt={project.title}
                          class="project-slide"
                        />
                      {/if}
                    {/key}
                  {/if}
                  <button
                    type="button"
                    class="slide-btn next"
                    on:click|stopPropagation={() => nextImage(project.id)}
                    aria-label="Next image"
                  >
                    <svg class="chevron" viewBox="0 0 24 24" width="48" height="48">
                      <polyline class="outline" points="15 18 9 12 15 6"></polyline>
                      <polyline class="main" points="15 18 9 12 15 6"></polyline>
                    </svg>
                  </button>
                </div>
              {:else}
                <img src={project.preview} alt={project.title} class="project-preview" />
              {/if}
              <button
                type="button"
                class="expand-btn"
                on:click|stopPropagation={() => toggleExpand(project.id)}
                aria-label="Toggle expand"
              >
                <svg class="chevron" viewBox="0 0 24 24" width="24" height="24">
                  <polyline points="6 9 12 15 18 9"></polyline>
                </svg>
              </button>
            </div>
            {#if expandedId === project.id}
              <div class="project-info">
                <p class="publication">{project.publication}</p>
                <p class="description">{@html project.description}</p>
                {#if project.awards}
                  <div class="awards-list">
                    {#each (Array.isArray(project.awards) ? project.awards : [project.awards]) as award}
                      <span class="awards">{award}</span>
                    {/each}
                  </div>
                {/if}
                <div class="tags">
                  {#each project.tags as tag}
                    <span class="tag">{tag}</span>
                  {/each}
                </div>
                {#if project.link}
                  <a href={project.link} target="_blank" class="project-link">
                    View live project
                    <svg class="external-icon" viewBox="0 0 20 20" aria-hidden="true">
                      <path
                        d="M20 9.01h-2.42V4.12l-8.38 8.38-.08.08-.08-.08-1.55-1.55-.08-.08.08-.08L15.87 2.42h-4.88V0h9.01v9.01Z"
                      />
                      <path
                        d="M2.42 5.71h5.49V3.29H0v16.7h16.7v-7.91h-2.41v5.49H2.42V5.71Z"
                      />
                    </svg>
                  </a>
                {/if}
              </div>
            {/if}
          </div>
        {/each}
      </div>
    </div>
  </section>
</main>
<Footer />

<style>
  main {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0px 20px;
    min-height: calc(100vh - 200px);
  }

  .projects {
    padding: 4rem 20px;
    background-color: #f8f8f8;
    margin: 0 -20px;
    max-width: 1200px;
  }

  .container {
    max-width: 800px;
    margin: 0 auto;
  }

  h1 {
     font-size: 2.5rem;
    color: #9b1312;
    margin-bottom: 1.5rem;
  }

p {
    font-family: 'Miller Text', Georgia, serif;
    font-size: 1.1rem;
    line-height: 1.8;
    margin-bottom: 1.5rem;
    color: #0a0a0a;
  }

  .projects-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .project-card {
    background: #918f8f;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    overflow: hidden;
    transition: box-shadow 0.3s ease, background-color 0.3s ease;
  }

  .project-card:hover {
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
    background-color: #0a0a0a;
  }

  .project-card.expanded {
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
    background-color: #0a0a0a;
  }

  .project-card h3 {
    font-size: 1.25rem;
    font-family: 'Poynter Gothic Text', 'Helvetica Neue', Arial, sans-serif;
    font-weight: 600;
    margin: 0.75rem 1rem;
    color: #ffffff;
  }

  .project-media {
    position: relative;
    width: 100%;
    aspect-ratio: 4 / 1;
    background-color: #f0f0f0;
    overflow: hidden;
    cursor: pointer;
  }

  .project-card.expanded .project-media {
    aspect-ratio: 16 / 9;
  }

  .project-swiper {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .project-slide {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .slide-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: none;
    padding: 0;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .slide-btn.prev {
    left: 12px;
  }

  .slide-btn.next {
    right: 12px;
  }

  .slide-btn .chevron .outline {
    stroke: rgba(255, 255, 255, 0.8);
    stroke-width: 5;
    fill: none;
    stroke-linecap: square;
    stroke-linejoin: miter;
  }

   .slide-btn .chevron .main {
    stroke: #0a0a0a;
    stroke-width: 2;
    fill: none;
    stroke-linecap: square;
    stroke-linejoin: miter;
  }

  .project-preview {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: grayscale(85%);
    transition: filter 0.3s ease;
  }

    .project-preview:hover {
        filter: grayscale(0%);
    }

  .expand-btn {
    position: absolute;
    bottom: 1rem;
    right: 1rem;
    background: #918f8f;
    border: none;
    border-radius: 50%;
    width: 44px;
    height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background 0.3s ease;
  }

  .expand-btn:hover {
    background: #9b1312;
  }

  .chevron {
    stroke: white;
    stroke-width: 2;
    fill: none;
    stroke-linecap: round;
    stroke-linejoin: round;
    transition: transform 0.3s ease;
  }

  .project-card.expanded .chevron {
    transform: rotate(180deg);
  }

  .project-info {
    padding: 0.75rem 1.25rem;
    background-color: #ffffff;
  }

  .description {
    color: #0a0a0a;
    line-height: 1.2;
    margin-bottom: 1.25rem;
    font-family: 'Poynter Gothic Text', 'Helvetica Neue', Arial, sans-serif;
    font-size: 1.05rem;
  }

  .description :global(a) {
    color: #9b1312;
    text-decoration: none;
    transition: color 0.3s ease;
  }

  .description :global(a:hover) {
    color: #918f8f;
  }

  .description :global(a:visited) {
    color: #0a0a0a;
  }

  .awards-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }

  .awards {
    display: inline-block;
    line-height: 1;
    font-family: 'Poynter Gothic Text', 'Helvetica Neue', Arial, sans-serif;
    font-size: .85rem;
    font-weight: 600;
    color: #0a0a0a;
    background-color: #E5DEA4;
    border-radius: 4px;
    padding: 0.5rem 0.5rem;
  }

   .publication {
    color: #0a0a0a;
    line-height: 1;
    font-family: 'Poynter Gothic Text', 'Helvetica Neue', Arial, sans-serif;
    font-style: italic;
    font-size: 0.875rem;
    text-align: right;
    margin: 0 0 -.5em;
  }

  .tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }

  .tag {
    display: inline-block;
    background-color: #9b1312;
    color: #ffffff;
    padding: 0.25rem 0.75rem;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 600;
  }

  .project-link {
    display: inline-block;
    color: #9b1312;
    text-decoration: none;
    font-weight: 600;
    transition: color 0.3s ease;
  }

  .project-link:hover {
    color: #0a0a0a;
  }

  .external-icon {
    width: 16px;
    height: 16px;
    margin-left: 0.4rem;
    vertical-align: baseline;
    fill: currentColor;
  }

  @media (max-width: 768px) {
    .projects {
      padding: 2rem 20px;
    }

    h1 {
      font-size: 2rem;
      margin-bottom: 2rem;
    }

    .projects-grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
  }
</style>
