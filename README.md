# octopus-rift-site
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Octopus Rift</title>

<!-- Fonts: Josefin Sans (Headings) & Oxygen (Body/Taglines) -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
href="https://fonts.googleapis.com/css2?family=Josefin+Sans:wght@400;600;700&family=Oxygen:wght@300;400;700&display=swap"
rel="stylesheet"
/>

<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<style>
:root {
  --outer-bg: #090517;
  --deep-bg: #0c0722;
  --cyan: #38d6ff;
  --magenta: #d946ef;
  --violet: #6d28d9;
}

* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  padding: 0;
  min-height: 100vh;
  background: radial-gradient(circle at 50% 0%, #140936 0%, var(--outer-bg) 58%, var(--deep-bg) 100%);
  color: #f8fafc;
  font-family: 'Oxygen', sans-serif;
  overflow-x: hidden;
}

.font-hud {
  font-family: 'Josefin Sans', sans-serif;
}

/* Centered rounded-rectangle hero card matching Gemini_Generated_Image_ada01cfa_4.jpeg */
.hero-card {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 10;
  min-height: 540px;
  border-radius: 22px;
  overflow: hidden;
  background:
	radial-gradient(circle at 22% 85%, rgba(155, 38, 255, 0.72) 0%, rgba(155, 38, 255, 0) 56%),
	radial-gradient(circle at 12% 28%, rgba(16, 18, 84, 0.92) 0%, rgba(16, 18, 84, 0) 60%),
	linear-gradient(125deg, #090517 0%, #160c54 48%, #4d1294 82%, #0c0722 100%);
  box-shadow:
	0 0 0 1px rgba(129, 140, 248, 0.24),
	0 30px 90px rgba(0, 0, 0, 0.92),
	inset 0 0 70px rgba(56, 214, 255, 0.08);
}

@media (max-width: 900px) {
  .hero-card {
	aspect-ratio: auto;
	min-height: 620px;
  }
}

/* Faithful backdrop image layer with fallback to the SVG artwork */
.hero-backdrop-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  pointer-events: none;
  user-select: none;
  transition: opacity 0.25s ease, filter 0.25s ease;
}

/* On subpages, blend the baked-in left logo/text area while preserving the right cyborg & highway */
.hero-card.is-subpage .hero-backdrop-img {
  filter: saturate(1.08) contrast(1.04);
}

.subpage-left-mask {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 58%;
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.25s ease;
  background:
	radial-gradient(circle at 25% 50%, rgba(12, 7, 34, 0.96) 0%, rgba(17, 10, 58, 0.92) 64%, rgba(17, 10, 58, 0) 100%),
	linear-gradient(90deg, #0c0722 0%, #160c4c 68%, rgba(22, 12, 76, 0) 100%);
}

.hero-card.is-subpage .subpage-left-mask {
  opacity: 1;
}

/* Left-to-right blend over the artwork so the HUD panel stays crisp */
.card-vignette {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
	linear-gradient(
	  180deg,
	  rgba(9, 5, 23, 0.56) 0%,
	  rgba(9, 5, 23, 0) 24%,
	  rgba(12, 7, 34, 0.24) 100%
	);
}

/* Top-right bracketed HUD buttons aligned over the hero header bar */
.hud-nav-btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 38px;
  padding: 0 13px;
  font-family: 'Josefin Sans', sans-serif;
  font-weight: 600;
  font-size: 11.5px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: #eef6ff;
  background: linear-gradient(180deg, rgba(12, 7, 34, 0.86), rgba(22, 12, 64, 0.9));
  border: 1.5px solid rgba(56, 214, 255, 0.65);
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 9px), calc(100% - 9px) 100%, 0 100%);
  box-shadow: inset 0 0 12px rgba(56, 214, 255, 0.18), 0 6px 18px rgba(0, 0, 0, 0.55);
  transition: transform 0.16s ease, box-shadow 0.16s ease, border-color 0.16s ease;
  cursor: pointer;
  white-space: nowrap;
  text-decoration: none;
}

.hud-nav-btn::before,
.hud-nav-btn::after {
  content: '';
  position: absolute;
  width: 7px;
  height: 7px;
  pointer-events: none;
}

.hud-nav-btn::before {
  top: 4px;
  left: 4px;
  border-top: 1.5px solid #67e8f9;
  border-left: 1.5px solid #67e8f9;
}

.hud-nav-btn::after {
  bottom: 4px;
  right: 4px;
  border-bottom: 1.5px solid #e879f9;
  border-right: 1.5px solid #e879f9;
}

.hud-nav-btn:hover {
  transform: translateY(-1px);
  border-color: #f0abfc;
  box-shadow: 0 0 18px rgba(56, 214, 255, 0.35), 0 0 24px rgba(217, 70, 239, 0.35);
}

.hud-nav-btn[aria-current="page"]:not(.hud-donate) {
  border-color: #67e8f9;
  background: linear-gradient(180deg, rgba(24, 62, 118, 0.94), rgba(64, 22, 118, 0.94));
  box-shadow: 0 0 22px rgba(56, 214, 255, 0.55), inset 0 0 12px rgba(232, 121, 249, 0.28);
}

.hud-donate {
  background: linear-gradient(90deg, rgba(56, 189, 248, 0.82) 0%, rgba(168, 85, 247, 0.9) 55%, rgba(232, 121, 249, 0.95) 100%);
  border-color: #f5d0fe;
  color: #ffffff;
  text-shadow: 0 1px 8px rgba(10, 5, 32, 0.75);
  box-shadow: 0 0 24px rgba(217, 70, 239, 0.6), 0 0 14px rgba(56, 214, 255, 0.38);
}

.hud-donate::before {
  border-color: #ffffff;
}

.hud-donate::after {
  border-color: #fdf4ff;
}

/* Expanded cyberpunk HUD panel for subpages */
.cyber-box {
  position: relative;
  background:
	linear-gradient(180deg, rgba(56, 214, 255, 0.08) 0%, rgba(56, 214, 255, 0) 2px),
	repeating-linear-gradient(
	  0deg,
	  rgba(255, 255, 255, 0.025) 0px,
	  rgba(255, 255, 255, 0.025) 1px,
	  transparent 1px,
	  transparent 4px
	),
	linear-gradient(155deg, rgba(9, 14, 44, 0.95), rgba(24, 10, 66, 0.93));
  border: 1.5px solid rgba(56, 214, 255, 0.65);
  clip-path: polygon(0 0, calc(100% - 26px) 0, 100% 26px, 100% 100%, 26px 100%, 0 calc(100% - 26px));
  box-shadow:
	0 0 40px rgba(155, 38, 255, 0.28),
	inset 0 0 30px rgba(56, 214, 255, 0.14);
}

.cyber-box::before,
.cyber-box::after {
  content: '';
  position: absolute;
  width: 18px;
  height: 18px;
  pointer-events: none;
}

.cyber-box::before {
  top: 8px;
  left: 8px;
  border-top: 2px solid #38d6ff;
  border-left: 2px solid #38d6ff;
}

.cyber-box::after {
  bottom: 8px;
  right: 8px;
  border-bottom: 2px solid #e879f9;
  border-right: 2px solid #e879f9;
}

.stage-swap {
  transition: opacity 0.22s ease, transform 0.22s ease;
}

.stage-swap.is-leaving {
  opacity: 0;
  transform: translateY(8px);
}
</style>
</head>
<body class="flex flex-col items-center justify-center min-h-screen px-3 py-5 sm:px-6 sm:py-8">

<div class="w-full max-w-[1220px] flex flex-col items-center">
<!-- Faithful Rounded-Rectangle Hero Card -->
<section id="heroCard" class="hero-card" aria-label="Octopus Rift Hero Layout">

  <!-- Uploaded Hero Image Backdrop (with SVG fallback if needed) -->
  <img
	id="heroBackdropImg"
	src="Gemini_Generated_Image_ada01cfa_4.jpeg"
	alt="Octopus Rift cyberpunk hero backdrop"
	class="hero-backdrop-img"
	onerror="this.style.display='none'; document.getElementById('fallbackArtwork').classList.remove('hidden');"
  />

  <!-- Fallback Inline SVG Artwork -->
  <svg
	id="fallbackArtwork"
	class="hidden absolute inset-0 w-full h-full object-cover pointer-events-none select-none"
	viewBox="0 0 1408 880"
	preserveAspectRatio="xMidYMid slice"
	xmlns="http://www.w3.org/2000/svg"
	aria-hidden="true"
  >
	<defs>
	  <linearGradient id="bgSky" x1="0%" y1="0%" x2="100%" y2="100%">
		<stop offset="0%" stop-color="#090517" />
		<stop offset="48%" stop-color="#220a69" />
		<stop offset="82%" stop-color="#7c19b8" />
		<stop offset="100%" stop-color="#0c0722" />
	  </linearGradient>
	</defs>
	<rect width="1408" height="880" fill="url(#bgSky)" />
  </svg>

  <!-- Left-side mask on subpages so the expanded cyberpunk HUD box reads cleanly -->
  <div class="subpage-left-mask"></div>

  <!-- Readability & Depth Vignette -->
  <div class="card-vignette"></div>

  <!-- Content Layer inside Hero Card -->
  <div class="relative z-10 h-full flex flex-col justify-between p-5 sm:p-7 lg:p-8">

	<!-- Top-Right HUD Hotspot / Button Bar -->
	<header class="flex items-center justify-start gap-3">
	  <nav aria-label="Primary HUD Navigation" class="flex flex-wrap items-center justify-start gap-2 sm:gap-2.5">
		<button type="button" data-nav="home" class="hud-nav-btn">HOME</button>
		<button type="button" data-nav="directives" class="hud-nav-btn">DIRECTIVES</button>
		<button type="button" data-nav="protocols" class="hud-nav-btn">PROTOCOLS</button>
		<button type="button" data-nav="origin" class="hud-nav-btn">ORIGIN</button>
		<button type="button" data-nav="comms" class="hud-nav-btn">COMMS</button>
		<button type="button" data-nav="donate" class="hud-nav-btn hud-donate">DONATE</button>
	  </nav>
	</header>

	<!-- Left Stage: Renders the HUD box for Home (embedded hello.jpg) and all subpages -->
	<main id="stageContainer" class="stage-swap my-auto w-full max-w-[590px] pt-6 lg:pt-0 lg:pl-4">
	  <!-- Rendered by JavaScript -->
	</main>

	<!-- Bottom Spacer for Balanced Framing -->
	<div class="h-1 sm:h-2"></div>
  </div>
</section>

<!-- Footer Controls: Nonprofit Meta -->
<div class="w-full flex flex-wrap items-center justify-between gap-3 px-2 pt-3.5 text-xs text-slate-400">
  <div class="flex flex-wrap items-center gap-x-3 gap-y-1">
	<span class="font-hud tracking-[0.18em] uppercase text-slate-200">octopusrift.org</span>
	<span>501(c)(3) · Pasco County, FL</span>
  </div>
</div>
</div>

<script>
(function () {
  const state = { page: 'home' };

  const content = {
	home: {
	  imageSrc: 'https://www.dropbox.com/scl/fi/gw7klaptly0e7h27wdk5p/OctopusRiftLogo.png?rlkey=58se2gzogcq7qcodli62zidf3&st=7rpahwnv&raw=1',
	  imageAlt: 'Octopus Rift',
	  isHomeImage: true
	},
	directives: {
	  tag: 'DIRECTIVES // 01',
	  heading: 'Directives',
	  lead: 'Mission Overview // Operational Programs',
	  pillars: [
		{ title: '01 / Student Education Enrichment', copy: 'Expanding access to technology, critical thinking, and hands-on learning via Odyssey of the Mind & FIRST Robotics.' },
		{ title: '02 / 3D Printing & Fabrication', copy: 'Rapid prototyping, engineering, and additive manufacturing workflows.' },
		{ title: '03 / Digital Media & Creative Arts', copy: 'Graphic design, digital storytelling, 3D modeling, and creative workflows through the use of AI Tools.' },
		{ title: '04 / Scholarship Opportunities', copy: 'Providing financial support to college bound students graduating from Pasco County Schools.' }
	  ],
	  actionLabel: 'View Protocols',
	  actionTarget: 'protocols'
	},
	protocols: {
	  tag: 'PROTOCOLS // 02',
	  heading: 'Protocols',
	  lead: 'Supporting Pasco County Students',
	  pillars: [
		{ title: '501(c)(3)', copy: 'Tax exempt charitable organization under Section 501(c)(3) of the Internal Revenue Code. Donations are tax deductible as allowed by law.' },
		{ title: 'FL Non-Profit', copy: 'Registered Non-Profit Organization in Florida.' },
		{ title: 'Equal Opportunity', copy: 'No discrimination based upon age, ethnicity, ancestry, gender, national origin, disability, race, size, religion, sexual orientation, socioeconomic background, or any other status prohibited by applicable law.' }
	  ],
	  actionLabel: 'Our Origin',
	  actionTarget: 'origin'
	},
	origin: {
	  tag: 'ORIGIN // 03',
	  heading: 'Origin',
	  lead: 'Serving our community since 2021',
	  pillars: [
		{ title: 'Seeding Worlds', copy: 'Our slogan "Seeding Worlds" represents a students ability to chart their own path through the use of creativity and exploration.' },
		{ title: 'Mission', copy: 'Helping students explore their creative minds.' },
		{ title: 'Why we do it?', copy: 'As school programs tend to focus on the logical mind, our goal is to help reduce barriers to participation in order to give students opportunities to develop their creative side.' }
	  ],
	  actionLabel: 'Open Comms',
	  actionTarget: 'comms'
	},
	comms: {
	  tag: 'COMMS // 04',
	  heading: 'Comms',
	  lead: 'Direct all inquiries to bits@octopusrift.org',
	  pillars: [
		{ title: 'Direct Email', copy: 'General questions and correspondence.' },
		{ title: 'Odyssey of the Mind', copy: 'Community Odyssey of the Mind Team inquires.' },
		{ title: 'Parent & School Outreach', copy: 'Coordinate mentoring and sponsorship partnerships.' },
		{ title: 'Scholarship Opportunities', copy: 'Eligible to graduating students. Submit resume including GPA, volunteering, & extracuricular involvement.' },
		{ title: 'Get Involved', copy: 'Would you like to join our cause?' }
	  ],
	  actionLabel: 'Donate',
	  actionTarget: 'donate'
	},
	donate: {
	  tag: 'DONATE // 05',
	  heading: 'Donate',
	  lead: 'Donations to Octopus Rift are tax deductible as allowed by law.',
	  isDonate: true
	}
  };

  const heroCard = document.getElementById('heroCard');
  const stage = document.getElementById('stageContainer');
  const navButtons = Array.from(document.querySelectorAll('[data-nav]'));

  function renderStage() {
	const current = state.page;
	heroCard.classList.add('is-subpage');

	navButtons.forEach((btn) => {
	  if (btn.getAttribute('data-nav') === current) {
		btn.setAttribute('aria-current', 'page');
	  } else {
		btn.removeAttribute('aria-current');
	  }
	});

	const data = content[current];
	const PAYPAL_DONATE_URL = 'https://www.paypal.com/donate/?hosted_button_id=E2ENWG8EXG368';

	if (data.isHomeImage) {
	  stage.innerHTML = `
		<div class="cyber-box p-5 sm:p-6 flex items-center justify-center min-h-[160px]">
		  <img
			src="${data.imageSrc}"
			alt="${data.imageAlt}"
			class="max-h-44 w-auto max-w-full object-contain rounded"
		  />
		</div>
	  `;
	  return;
	}

	let bodyHtml = '';

	if (data.isDonate) {
	  bodyHtml = `
		<div class="mt-4 space-y-4">
		  <div class="px-3.5 py-3 rounded bg-[#090517]/82 border-l-2 border-fuchsia-400 text-xs sm:text-sm text-slate-200 leading-relaxed">
			Charitable donations help us provide support to Student Education Enrichment, 3D Printing, Digital Media, Student Robotics, and Scholarships.
		  </div>
		  <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
			<a
			  href="${PAYPAL_DONATE_URL}"
			  target="_blank"
			  rel="noopener noreferrer"
			  class="hud-nav-btn hud-donate"
			>DONATE VIA PAYPAL</a>
			<span class="font-hud text-[11px] tracking-[0.18em] uppercase text-fuchsia-200/80">Octopus Rift</span>
		  </div>
		</div>
	  `;
	} else {
	  bodyHtml = `
		<div class="mt-3.5 space-y-2">
		  ${data.pillars.map((p) => `
			<div class="px-3 py-2.5 rounded bg-[#090517]/78 border-l-2 border-cyan-400">
			  <div class="font-hud text-xs sm:text-sm font-semibold uppercase tracking-wider text-white">${p.title}</div>
			  <p class="text-xs text-slate-300 mt-0.5 leading-snug">${p.copy}</p>
			</div>
		  `).join('')}
		  <div class="pt-1.5 flex items-center justify-between gap-3">
			<button type="button" data-nav="${data.actionTarget}" class="hud-nav-btn">${data.actionLabel}</button>
			<span class="font-hud text-[11px] tracking-[0.18em] uppercase text-fuchsia-200/80">Octopus Rift</span>
		  </div>
		</div>
	  `;
	}

	stage.innerHTML = `
	  <div class="cyber-box p-5 sm:p-6">
		<div class="flex items-center justify-between gap-2">
		  <span class="font-hud text-[11px] tracking-[0.22em] uppercase text-cyan-300">${data.tag}</span>
		</div>
		<h1 class="font-hud text-2xl sm:text-3xl font-semibold tracking-wider text-white mt-1.5">
		  ${data.heading}
		</h1>
		<p class="text-xs sm:text-sm text-slate-200/90 mt-1 leading-relaxed">
		  ${data.lead}
		</p>
		${bodyHtml}
	  </div>
	`;

	stage.querySelectorAll('[data-nav]').forEach((el) => {
	  el.addEventListener('click', () => navigateTo(el.getAttribute('data-nav')));
	});
  }

  function navigateTo(target) {
	if (!target || target === state.page) return;
	stage.classList.add('is-leaving');
	setTimeout(() => {
	  state.page = target;
	  renderStage();
	  stage.classList.remove('is-leaving');
	}, 140);
  }

  navButtons.forEach((btn) => {
	btn.addEventListener('click', () => navigateTo(btn.getAttribute('data-nav')));
  });

  renderStage();
})();
</script>
</body>
</html>
