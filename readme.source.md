```aura
<div
  style={{
    display: 'flex',
    position: 'relative',
    width: 820,
    height: 520,
    background: '#05080c',
    alignItems: 'center',
    justifyContent: 'center',
    overflow: 'hidden',
    fontFamily: 'monospace',
  }}
>
  <style>{`
    @keyframes pulsePill { 0%, 100% { opacity: 0.45; } 50% { opacity: 1; } }
    @keyframes scanBeam  { 0% { transform: translateY(0px); opacity: 0; } 12% { opacity: 0.55; } 88% { opacity: 0.55; } 100% { transform: translateY(360px); opacity: 0; } }
    @keyframes traceTop  { 0% { transform: translateX(0px); opacity: 0; } 15% { opacity: 1; } 85% { opacity: 1; } 100% { transform: translateX(480px); opacity: 0; } }
    @keyframes traceBot  { 0% { transform: translateX(0px); opacity: 0; } 15% { opacity: 1; } 85% { opacity: 1; } 100% { transform: translateX(-480px); opacity: 0; } }
    @keyframes hudBreath { 0%, 100% { opacity: 0.75; } 50% { opacity: 1; } }

    #pill0, #pill3, #pill6, #pill9  { animation: pulsePill 2.2s ease-in-out infinite; }
    #pill1, #pill4, #pill7, #pill10 { animation: pulsePill 2.2s ease-in-out 0.45s infinite; }
    #pill2, #pill5, #pill8, #pill11 { animation: pulsePill 2.2s ease-in-out 0.9s infinite; }

    #scanLine  { animation: scanBeam 4.5s linear infinite; }
    #energyTop { animation: traceTop 3.2s linear infinite; }
    #energyBot { animation: traceBot 3.2s linear infinite; }
    #hudTitle  { animation: hudBreath 3s ease-in-out infinite; }
  `}</style>

  {/* Ambient cyan corner glows */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 35,
      top: 30,
      width: 240,
      height: 150,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(0,235,255,0.22) 0%, rgba(0,0,0,0) 72%)',
    }}
  />
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      right: 35,
      top: 30,
      width: 260,
      height: 170,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(0,235,255,0.28) 0%, rgba(0,0,0,0) 72%)',
    }}
  />
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 35,
      bottom: 30,
      width: 240,
      height: 150,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(0,235,255,0.2) 0%, rgba(0,0,0,0) 72%)',
    }}
  />
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      right: 35,
      bottom: 30,
      width: 240,
      height: 150,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(0,235,255,0.2) 0%, rgba(0,0,0,0) 72%)',
    }}
  />

  {/* Exact Mecha HUD Frame SVG */}
  <svg width="820" height="520" viewBox="0 0 820 520" xmlns="http://w3.org">
    {/* === DARK METALLIC CHASSIS ARMOR BASE === */}
    <polygon
      points="95,45 275,45 292,62 528,62 545,45 725,45 775,95 775,212 784,225 784,295 775,308 775,425 725,475 545,475 528,458 292,458 275,475 95,475 45,425 45,308 36,295 36,225 45,212 45,95"
      fill="#09131c"
      fillOpacity="0.92"
      stroke="#5eeeff"
      strokeWidth="2.2"
      strokeLinejoin="round"
    />

    {/* === INNER VIEWPORT CUTOUT === */}
    <polygon
      points="128,88 265,88 282,102 538,102 555,88 692,88 732,128 732,205 720,218 720,302 732,315 732,392 692,432 555,432 538,418 282,418 265,432 128,432 88,392 88,315 100,302 100,218 88,205 88,128"
      fill="#03070b"
      stroke="#1c5c70"
      strokeWidth="1.5"
      strokeLinejoin="round"
    />

    {/* === SUBTLE GLASS SCRATCH / REFLECTION LINES INSIDE SCREEN === */}
    <line x1="115" y1="145" x2="210" y2="95" stroke="#aef6ff" strokeOpacity="0.14" strokeWidth="1.2" />
    <line x1="605" y1="185" x2="715" y2="305" stroke="#aef6ff" strokeOpacity="0.12" strokeWidth="1" />
    <line x1="295" y1="102" x2="345" y2="175" stroke="#aef6ff" strokeOpacity="0.1" strokeWidth="1" />

    {/* === OUTER CHROME & CYAN DOUBLE BEVEL LINES === */}
    {/* Top Left & Right Bevel Armor */}
    <polyline
      points="54,102 102,54 270,54 288,72 532,72 550,54 718,54 766,102"
      fill="none"
      stroke="#d8fbff"
      strokeWidth="2.5"
      strokeLinejoin="round"
    />
    <polyline
      points="66,112 112,66 258,66 276,82 544,82 562,66 708,66 754,112"
      fill="none"
      stroke="#00e5ff"
      strokeWidth="1.6"
      strokeLinejoin="round"
    />

    {/* Bottom Left & Right Bevel Armor */}
    <polyline
      points="54,418 102,466 270,466 288,448 532,448 550,466 718,466 766,418"
      fill="none"
      stroke="#d8fbff"
      strokeWidth="2.5"
      strokeLinejoin="round"
    />
    <polyline
      points="66,408 112,454 258,454 276,438 544,438 562,454 708,454 754,408"
      fill="none"
      stroke="#00e5ff"
      strokeWidth="1.6"
      strokeLinejoin="round"
    />

    {/* Left Side Mechanical Struts */}
    <polyline
      points="54,102 54,215 44,228 44,292 54,305 54,418"
      fill="none"
      stroke="#a8f7ff"
      strokeWidth="2"
    />
    <polyline
      points="76,122 76,208 86,220 86,300 76,312 76,398"
      fill="none"
      stroke="#00e5ff"
      strokeWidth="1.5"
    />

    {/* Right Side Mechanical Struts */}
    <polyline
      points="766,102 766,215 776,228 776,292 766,305 766,418"
      fill="none"
      stroke="#a8f7ff"
      strokeWidth="2"
    />
    <polyline
      points="744,122 744,208 734,220 734,300 744,312 744,398"
      fill="none"
      stroke="#00e5ff"
      strokeWidth="1.5"
    />

    {/* === HEAVY CORNER PLATING HIGHLIGHTS === */}
    <polygon points="688,46 725,46 774,95 774,132 752,110 710,68" fill="#5ceeff" fillOpacity="0.45" stroke="#ffffff" strokeWidth="1.4" />
    <polygon points="95,46 132,46 110,68 68,110 46,132 46,95" fill="#5ceeff" fillOpacity="0.28" stroke="#aef6ff" strokeWidth="1.2" />
    <polygon points="46,388 68,410 110,452 132,474 95,474 46,425" fill="#5ceeff" fillOpacity="0.28" stroke="#aef6ff" strokeWidth="1.2" />
    <polygon points="774,388 752,410 710,452 688,474 725,474 774,425" fill="#5ceeff" fillOpacity="0.28" stroke="#aef6ff" strokeWidth="1.2" />

    {/* === DIAGONAL CORNER TRUSSES & TECH VENT HATCHES === */}
    <polyline points="118,88 148,118 205,118 225,102" fill="none" stroke="#38c9e8" strokeWidth="1.4" />
    <polyline points="702,88 672,118 615,118 595,102" fill="none" stroke="#38c9e8" strokeWidth="1.4" />
    <polyline points="118,432 148,402 205,402 225,418" fill="none" stroke="#38c9e8" strokeWidth="1.4" />
    <polyline points="702,432 672,402 615,402 595,418" fill="none" stroke="#38c9e8" strokeWidth="1.4" />

    {/* Micro corner vent ticks */}
    {[0, 1, 2, 3, 4, 5].map((i) => (
      <g key={i}>
        <line x1={82 + i * 7} y1={134 - i * 6} x2={92 + i * 7} y2={144 - i * 6} stroke="#5ceeff" strokeWidth="1.3" strokeOpacity="0.7" />
        <line x1={82 + i * 7} y1={386 + i * 6} x2={92 + i * 7} y2={376 + i * 6} stroke="#5ceeff" strokeWidth="1.3" strokeOpacity="0.7" />
      </g>
    ))}

    {/* === CENTER TOP & BOTTOM HUD SENSOR BARS === */}
    <rect x="335" y="76" width="150" height="4" rx="2" fill="#e6ffff" />
    <polygon points="330,418 345,405 475,405 490,418" fill="#0d2230" stroke="#00e5ff" strokeWidth="1.4" />
    <rect x="355" y="410" width="110" height="3" rx="1.5" fill="#70f3ff" />
    {[0, 1, 2, 3, 4, 5].map((i) => (
      <rect key={i} x={358 + i * 18} y={401} width="10" height="2.5" fill="#00e5ff" />
    ))}

    {/* === CORNER SCREW / RIVET NODES === */}
    {[, [685, 98], [135, 422], [685, 422],
, [722, 138], [98, 382], [722, 382],
    ].map(([cx, cy], idx) => (
      <circle key={idx} cx={cx} cy={cy} r="2.2" fill="#aef6ff" />
    ))}
  </svg>

  {/* === PULSING CYAN THRUSTER PILLS === */}
  {[
    { l: 152, t: 72, w: 30, h: 7 },
    { l: 190, t: 72, w: 30, h: 7 },
    { l: 600, t: 72, w: 30, h: 7 },
    { l: 638, t: 72, w: 30, h: 7 },
    { l: 152, t: 441, w: 30, h: 7 },
    { l: 190, t: 441, w: 30, h: 7 },
    { l: 600, t: 441, w: 30, h: 7 },
    { l: 638, t: 441, w: 30, h: 7 },
    { l: 62, t: 152, w: 7, h: 36 },
    { l: 62, t: 332, w: 7, h: 36 },
    { l: 751, t: 152, w: 7, h: 36 },
    { l: 751, t: 332, w: 7, h: 36 },
  ].map((p, i) => (
    <div
      key={i}
      id={`pill${i}`}
      style={{
        display: 'flex',
        position: 'absolute',
        left: p.l,
        top: p.t,
        width: p.w,
        height: p.h,
        borderRadius: 4,
        background: '#d6fcff',
        boxShadow: '0 0 12px rgba(0,229,255,0.95)',
      }}
    />
  ))}

  {/* === ANIMATED ENERGY PULSES RUNNING ALONG TOP & BOTTOM RAILS === */}
  <div
    id="energyTop"
    style={{
      display: 'flex',
      position: 'absolute',
      left: 140,
      top: 53,
      width: 65,
      height: 3,
      borderRadius: 2,
      background: 'linear-gradient(90deg, rgba(0,229,255,0), #ffffff, rgba(0,229,255,0))',
      boxShadow: '0 0 10px rgba(0,229,255,0.95)',
    }}
  />
  <div
    id="energyBot"
    style={{
      display: 'flex',
      position: 'absolute',
      left: 615,
      top: 465,
      width: 65,
      height: 3,
      borderRadius: 2,
      background: 'linear-gradient(90deg, rgba(0,229,255,0), #ffffff, rgba(0,229,255,0))',
      boxShadow: '0 0 10px rgba(0,229,255,0.95)',
    }}
  />

  {/* === ANIMATED HOLOGRAPHIC SCANLINE INSIDE VIEWPORT === */}
  <div
    id="scanLine"
    style={{
      display: 'flex',
      position: 'absolute',
      left: 110,
      top: 95,
      width: 600,
      height: 2,
      background: 'linear-gradient(90deg, rgba(0,229,255,0), rgba(0,229,255,0.75), rgba(0,229,255,0))',
    }}
  />

  ```
