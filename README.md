<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 560" width="1200" height="560" role="img" aria-label="About Ibrahim Aftab — developer pass, what I do, learning and next steps">
  <title>About Ibrahim Aftab — Developer Pass &amp; Full-Stack Overview</title>
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#040b0e" />
      <stop offset="0.55" stop-color="#08161d" />
      <stop offset="1" stop-color="#0b222c" />
    </linearGradient>

    <radialGradient id="glow" cx="0.5" cy="0.5" r="0.5">
      <stop offset="0" stop-color="#38e8ff" stop-opacity="0.32" />
      <stop offset="1" stop-color="#38e8ff" stop-opacity="0" />
    </radialGradient>

    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M40 0H0V40" fill="none" stroke="#38e8ff" stroke-opacity="0.06" />
    </pattern>

    <linearGradient id="cardBg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#0e242e" />
      <stop offset="1" stop-color="#061015" />
    </linearGradient>

    <linearGradient id="glass" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#38e8ff" stop-opacity="0.08" />
      <stop offset="1" stop-color="#38e8ff" stop-opacity="0.02" />
    </linearGradient>

    <linearGradient id="cyanStroke" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#6ff2ff" stop-opacity="0.85" />
      <stop offset="0.5" stop-color="#1cb5d8" stop-opacity="0.25" />
      <stop offset="1" stop-color="#38e8ff" stop-opacity="0.7" />
    </linearGradient>

    <linearGradient id="strap" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#0d3b49" />
      <stop offset="0.5" stop-color="#228ba6" />
      <stop offset="1" stop-color="#0d3b49" />
    </linearGradient>

    <linearGradient id="hl" gradientUnits="userSpaceOnUse" x1="440" y1="0" x2="900" y2="0">
      <stop offset="0" stop-color="#e0faff" />
      <stop offset="1" stop-color="#38e8ff" />
    </linearGradient>

    <clipPath id="outer">
      <rect width="1200" height="560" rx="28" />
    </clipPath>

    <clipPath id="photoClip">
      <rect x="94" y="136" width="272" height="250" rx="18" />
    </clipPath>
  </defs>

  <g clip-path="url(#outer)">
    <rect width="1200" height="560" fill="url(#bg)" />
    <rect width="1200" height="560" fill="url(#grid)" />

    <circle cx="230" cy="300" r="330" fill="url(#glow)" />
    <circle cx="980" cy="280" r="280" fill="url(#glow)" opacity="0.65" />

    <g>
      <animateTransform attributeName="transform" type="rotate" values="-1.4 230 0;1.4 230 0;-1.4 230 0" keyTimes="0;0.5;1" calcMode="spline" keySplines="0.45 0 0.55 1;0.45 0 0.55 1" dur="7s" repeatCount="indefinite" />

      <rect x="212" y="-4" width="36" height="76" fill="url(#strap)" />
      <rect x="212" y="-4" width="36" height="76" fill="none" stroke="#38e8ff" stroke-opacity="0.25" />
      <rect x="220" y="62" width="20" height="32" rx="6" fill="#94aeb8" stroke="#040b0e" stroke-width="1.5" />

      <rect x="70" y="86" width="320" height="440" rx="26" fill="url(#cardBg)" stroke="url(#cyanStroke)" stroke-width="1.6" />
      <rect x="206" y="94" width="48" height="7" rx="3.5" fill="#040b0e" />

      <text x="94" y="120" font-family="&#39;JetBrains Mono&#39;,&#39;SF Mono&#39;,Consolas,monospace" font-size="10" fill="#7fc4d4" letter-spacing="2.8">DEVELOPER PASS</text>
      <circle cx="364" cy="116" r="4.5" fill="#38e8ff">
        <animate attributeName="opacity" values="1;0.25;1" dur="2s" repeatCount="indefinite" />
      </circle>

      <g clip-path="url(#photoClip)">
        <rect x="94" y="136" width="272" height="250" fill="#081a22" />
        <circle cx="230" cy="260" r="95" fill="none" stroke="#38e8ff" stroke-opacity="0.18" stroke-dasharray="6 6" />
        <circle cx="230" cy="260" r="68" fill="#38e8ff" fill-opacity="0.07" />
        <circle cx="230" cy="232" r="36" fill="#38e8ff" fill-opacity="0.85" />
        <path d="M162 355 C162 305, 298 305, 298 355 Z" fill="#38e8ff" fill-opacity="0.85" />
        <rect x="172" y="348" width="116" height="24" rx="12" fill="#040b0e" fill-opacity="0.85" stroke="#38e8ff" stroke-opacity="0.4" />
        <text x="230" y="364" text-anchor="middle" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="11" font-weight="700" fill="#38e8ff">&lt;MeetTheDev/&gt;</text>
      </g>
      <rect x="94" y="136" width="272" height="250" rx="18" fill="none" stroke="#38e8ff" stroke-opacity="0.5" stroke-width="1.2" />

      <text x="94" y="424" font-family="Inter,&#39;Segoe UI&#39;,Roboto,Helvetica,Arial,sans-serif" font-size="25" font-weight="800" fill="#e8fbff" letter-spacing="0.5">IBRAHIM AFTAB</text>
      <text x="94" y="446" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="11.5" font-weight="600" fill="#38e8ff" letter-spacing="1.4">FULL-STACK DEVELOPER</text>

      <rect x="94" y="464" width="124" height="26" rx="8" fill="#38e8ff" fill-opacity="0.08" stroke="#38e8ff" stroke-opacity="0.35" />
      <text x="156" y="481" text-anchor="middle" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="10.5" fill="#bfeef7">KARACHI, PK</text>

      <rect x="228" y="464" width="138" height="26" rx="8" fill="#38e8ff" fill-opacity="0.14" stroke="#38e8ff" stroke-opacity="0.55" />
      <circle cx="244" cy="477" r="3.5" fill="#38e8ff" />
      <text x="303" y="481" text-anchor="middle" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="10.5" font-weight="700" fill="#e8fbff">VERIFIED DEV</text>

      <text x="94" y="511" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="9.5" fill="#5e96a6" letter-spacing="1.5">ID #511 // MEETTHEDEV</text>
    </g>

    <g font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="11.5" font-weight="600">
      <rect x="440" y="64" width="215" height="32" rx="16" fill="url(#glass)" stroke="#38e8ff" stroke-opacity="0.35" />
      <text x="547" y="84" text-anchor="middle" fill="#e8fbff" letter-spacing="1">ABOUT IBRAHIM AFTAB</text>

      <rect x="668" y="64" width="225" height="32" rx="16" fill="url(#glass)" stroke="#38e8ff" stroke-opacity="0.35" />
      <circle cx="686" cy="80" r="4" fill="#38e8ff">
        <animate attributeName="opacity" values="1;0.3;1" dur="1.8s" repeatCount="indefinite" />
      </circle>
      <text x="788" y="84" text-anchor="middle" fill="#9be7f5" letter-spacing="0.8">ACTIVE / OPEN TO BUILD</text>
    </g>

    <text x="440" y="162" font-family="Inter,&#39;Segoe UI&#39;,Roboto,Helvetica,Arial,sans-serif" font-size="52" font-weight="900" fill="url(#hl)" letter-spacing="1.5">WHAT I DO</text>

    <g transform="translate(440, 192)" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="12" fill="#bcebf5">
      <rect x="0" y="0" width="38" height="30" rx="5" fill="none" stroke="#38e8ff" stroke-width="1.8" />
      <line x1="0" y1="9" x2="38" y2="9" stroke="#38e8ff" stroke-width="1.8" />
      <circle cx="7" cy="4.5" r="1.3" fill="#38e8ff" />
      <circle cx="12" cy="4.5" r="1.3" fill="#38e8ff" />
      <text x="0" y="50" letter-spacing="1">FRONTEND</text>

      <g transform="translate(115, 0)">
        <rect x="0" y="0" width="36" height="12" rx="3" fill="none" stroke="#38e8ff" stroke-width="1.8" />
        <rect x="0" y="18" width="36" height="12" rx="3" fill="none" stroke="#38e8ff" stroke-width="1.8" />
        <circle cx="7" cy="6" r="1.5" fill="#38e8ff" />
        <circle cx="7" cy="24" r="1.5" fill="#38e8ff" />
        <text x="-8" y="50" letter-spacing="1">BACKEND</text>
      </g>

      <g transform="translate(225, 0)">
        <ellipse cx="18" cy="6" rx="16" ry="5" fill="none" stroke="#38e8ff" stroke-width="1.8" />
        <path d="M2 6 V18 C2 21, 34 21, 34 18 V6" fill="none" stroke="#38e8ff" stroke-width="1.8" />
        <path d="M2 18 V27 C2 30, 34 30, 34 27 V18" fill="none" stroke="#38e8ff" stroke-width="1.8" />
        <text x="-10" y="50" letter-spacing="1">DATABASE</text>
      </g>
    </g>

    <rect x="440" y="274" width="64" height="4" rx="2" fill="#38e8ff" />
    <text x="440" y="314" font-family="Inter,&#39;Segoe UI&#39;,Roboto,Helvetica,Arial,sans-serif" font-size="22" font-weight="500" fill="#d9f4fa">Building modern, responsive web apps</text>
    <text x="440" y="344" font-family="Inter,&#39;Segoe UI&#39;,Roboto,Helvetica,Arial,sans-serif" font-size="22" font-weight="500" fill="#8ec6d4">from frontend UI to backend APIs</text>

    <line x1="440" y1="382" x2="820" y2="382" stroke="#38e8ff" stroke-opacity="0.22" stroke-width="1" />
    <rect x="440" y="380" width="64" height="4" rx="2" fill="#38e8ff" />

    <text x="440" y="418" font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="13.5" font-weight="700" fill="#38e8ff" letter-spacing="1.5">CORE STACK &amp; FOCUS</text>

    <rect x="440" y="434" width="445" height="38" rx="10" fill="url(#glass)" stroke="#38e8ff" stroke-opacity="0.32" />
    <text x="458" y="458" font-family="Inter,&#39;Segoe UI&#39;,Roboto,Helvetica,Arial,sans-serif" font-size="13.5" font-weight="500" fill="#d9f4fa">React  •  Next.js  •  Node.js  •  Express  •  PostgreSQL</text>

    <g transform="translate(1015, 275)">
      <circle cx="0" cy="0" r="118" fill="none" stroke="#38e8ff" stroke-opacity="0.14" stroke-width="1" />
      <circle cx="0" cy="0" r="88" fill="none" stroke="#38e8ff" stroke-opacity="0.25" stroke-width="1" stroke-dasharray="4 4">
        <animateTransform attributeName="transform" type="rotate" from="0 0 0" to="360 0 0" dur="30s" repeatCount="indefinite" />
      </circle>

      <polygon points="0,-88 76,-44 76,44 0,88 -76,44 -76,-44" fill="#38e8ff" fill-opacity="0.04" stroke="#38e8ff" stroke-opacity="0.65" stroke-width="1.8" />
      <line x1="0" y1="-88" x2="0" y2="88" stroke="#38e8ff" stroke-opacity="0.2" />
      <line x1="-76" y1="-44" x2="76" y2="44" stroke="#38e8ff" stroke-opacity="0.2" />
      <line x1="-76" y1="44" x2="76" y2="-44" stroke="#38e8ff" stroke-opacity="0.2" />

      <path d="M-24 0 C-24 -16, -6 -16, 0 0 C6 16, 24 16, 24 0 C24 -16, 6 -16, 0 0 C-6 16, -24 16, -24 0 Z" fill="none" stroke="#38e8ff" stroke-width="3.5" stroke-linecap="round" />

      <circle cx="0" cy="-88" r="5.5" fill="#38e8ff" />
      <circle cx="76" cy="-44" r="5.5" fill="#38e8ff" />
      <circle cx="76" cy="44" r="5.5" fill="#38e8ff" />
      <circle cx="0" cy="88" r="5.5" fill="#38e8ff" />
      <circle cx="-76" cy="44" r="5.5" fill="#38e8ff" />
      <circle cx="-76" cy="-44" r="5.5" fill="#38e8ff" />

      <g font-family="&#39;JetBrains Mono&#39;,Consolas,monospace" font-size="10.5" font-weight="700" fill="#e8fbff" text-anchor="middle">
        <rect x="-36" y="-124" width="72" height="24" rx="12" fill="#071921" stroke="#38e8ff" stroke-opacity="0.6" />
        <text x="0" y="-108">REACT</text>

        <rect x="66" y="-76" width="76" height="24" rx="12" fill="#071921" stroke="#38e8ff" stroke-opacity="0.6" />
        <text x="104" y="-60">NODE.JS</text>

        <rect x="66" y="52" width="84" height="24" rx="12" fill="#071921" stroke="#38e8ff" stroke-opacity="0.6" />
        <text x="108" y="68">SUPABASE</text>

        <rect x="-40" y="100" width="80" height="24" rx="12" fill="#071921" stroke="#38e8ff" stroke-opacity="0.6" />
        <text x="0" y="116">EXPRESS</text>

        <rect x="-136" y="52" width="64" height="24" rx="12" fill="#071921" stroke="#38e8ff" stroke-opacity="0.6" />
        <text x="-104" y="68">SQL</text>

        <rect x="-142" y="-76" width="76" height="24" rx="12" fill="#071921" stroke="#38e8ff" stroke-opacity="0.6" />
        <text x="-104" y="-60">NEXT.JS</text>
      </g>
    </g>
  </g>
</svg>
