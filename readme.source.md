```aura
<div
  style={{
    display: 'flex',
    position: 'relative',
    width: 800,
    height: 450,
    background: '#050208',
    overflow: 'hidden',
    fontFamily: 'sans-serif',
  }}
>
  {/* Ambient pink -> purple -> gold color washes fading into the dark background */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: -60,
      top: -60,
      width: 420,
      height: 260,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(255,65,180,0.32) 0%, rgba(155,48,255,0.12) 50%, rgba(0,0,0,0) 75%)',
    }}
  />
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      right: -40,
      top: -40,
      width: 360,
      height: 280,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(255,200,85,0.28) 0%, rgba(215,65,165,0.14) 52%, rgba(0,0,0,0) 75%)',
    }}
  />
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 180,
      bottom: -90,
      width: 480,
      height: 220,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(168,55,255,0.3) 0%, rgba(255,195,75,0.16) 48%, rgba(0,0,0,0) 75%)',
    }}
  />

  {/* Top gradient accent bar fading pink -> purple -> gold */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 16,
      top: 10,
      width: 220,
      height: 4,
      borderRadius: 4,
      background: 'linear-gradient(90deg, #ff4db8 0%, #a838ff 55%, #ffd166 100%)',
    }}
  />

  {/* Bottom gradient accent bar fading purple -> pink -> gold */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 200,
      bottom: 10,
      width: 420,
      height: 4,
      borderRadius: 4,
      background: 'linear-gradient(90deg, #9d34ff 0%, #ff4db8 50%, #ffd166 100%)',
    }}
  />

  {/* Main HUD Circuit Frame & Wireframe Globe */}
  <svg width="800" height="450" viewBox="0 0 800 450" xmlns="http://w3.org">
    {/* === TOP BORDER CIRCUITS === */}
    {/* Outer pink-to-purple main rail */}
    <polyline
      points="12,95 12,18 245,18 275,45 470,45 495,20 600,20"
      fill="none"
      stroke="#ff4db8"
      strokeWidth="2.5"
      strokeLinejoin="round"
    />
    {/* Inner purple rail */}
    <polyline
      points="24,115 24,32 238,32 268,58 476,58 502,32 645,32"
      fill="none"
      stroke="#a838ff"
      strokeWidth="1.8"
      strokeLinejoin="round"
    />
    {/* Golden detail highlights & nodes */}
    <polyline
      points="272,18 290,34 455,34 472,18 595,18"
      fill="none"
      stroke="#ffd166"
      strokeWidth="2.5"
      strokeLinejoin="round"
    />
    <line x1="28" y1="45" x2="92" y2="45" stroke="#ffd166" strokeWidth="1.5" />
    <circle cx="92" cy="45" r="3.5" fill="#ffd166" />
    <circle cx="272" cy="18" r="3.5" fill="#ff4db8" />
    <circle cx="450" cy="45" r="3.5" fill="#ffd166" />
    <circle cx="595" cy="18" r="3.5" fill="#ffd166" />
    <circle cx="645" cy="32" r="3.5" fill="#ff4db8" />
    <polygon points="508,36 538,36 544,44 502,44" fill="#ffd166" fillOpacity="0.85" />

    {/* === LEFT VERTICAL BORDER === */}
    <polyline
      points="12,110 38,136 38,265 12,292 12,415 45,440"
      fill="none"
      stroke="#a838ff"
      strokeWidth="2"
      strokeLinejoin="round"
    />
    <polyline
      points="24,125 24,258 4,278"
      fill="none"
      stroke="#ff4db8"
      strokeWidth="3.5"
      strokeLinejoin="round"
    />
    <line x1="12" y1="145" x2="12" y2="245" stroke="#ffd166" strokeWidth="2.5" />
    <polygon points="10,305 18,305 18,385 10,385" fill="#ff4db8" fillOpacity="0.8" />

    {/* === BOTTOM BORDER CIRCUITS === */}
    {/* Left-to-center golden & pink track */}
    <polyline
      points="25,412 55,436 285,436 312,408 510,408 540,436 765,436 788,412"
      fill="none"
      stroke="#ff4db8"
      strokeWidth="2.5"
      strokeLinejoin="round"
    />
    <polyline
      points="68,424 278,424 305,398 515,398 545,424 755,424"
      fill="none"
      stroke="#a838ff"
      strokeWidth="1.8"
      strokeLinejoin="round"
    />
    {/* Accent blocks & nodes along bottom */}
    <polygon points="65,396 85,416 112,416 112,422 80,422 60,402" fill="#ffd166" />
    <polygon points="242,414 275,414 268,422 235,422" fill="#ffd166" />
    <circle cx="242" cy="418" r="3.5" fill="#ff4db8" />
    <circle cx="200" cy="436" r="4" fill="#ffd166" />
    <circle cx="318" cy="408" r="3.5" fill="#ffd166" />

    {/* Center-left glowing trapezoidal bar (gold -> pink) */}
    <polygon points="295,434 312,416 378,416 364,434" fill="#ffd166" fillOpacity="0.9" />

    {/* Center diagonal hash stripes */}
    {[0, 1, 2, 3, 4, 5, 6, 7].map((idx) => {
      const x = 374 + idx * 18;
      const color = idx < 4 ? '#ff4db8' : '#a838ff';
      return (
        <polygon
          key={idx}
          points={`${x},434 ${x + 11},418 ${x + 19},418 ${x + 8},434`}
          fill={color}
          fillOpacity="0.9"
        />
      );
    })}

    {/* Bottom-right golden & purple square LED blocks */}
    <circle cx="578" cy="410" r="3.5" fill="#ffd166" />
    <line x1="578" y1="410" x2="588" y2="422" stroke="#ffd166" strokeWidth="1.5" />
    {[0, 1, 2, 3, 4, 5, 6, 7, 8, 9].map((idx) => (
      <rect
        key={idx}
        x={594 + idx * 13}
        y={408}
        width="7"
        height="7"
        rx="1"
        fill={idx % 2 === 0 ? '#ffd166' : '#ff4db8'}
        fillOpacity="0.85"
      />
    ))}

    {/* === RIGHT VERTICAL BORDER === */}
    <polyline
      points="788,165 788,205 762,230 762,380 788,405"
      fill="none"
      stroke="#a838ff"
      strokeWidth="2"
      strokeLinejoin="round"
    />
    <polyline
      points="776,185 776,212 752,235 752,372 776,396"
      fill="none"
      stroke="#ff4db8"
      strokeWidth="2.5"
      strokeLinejoin="round"
    />
    <line x1="788" y1="255" x2="788" y2="355" stroke="#ffd166" strokeWidth="2.5" />

    {/* === TOP-RIGHT WIREFRAME SPHERE (Pink / Purple / Gold) === */}
    <g>
      {/* Outer sphere ring */}
      <circle cx="755" cy="42" r="92" fill="none" stroke="#ffd166" strokeWidth="2.2" strokeOpacity="0.9" />
      <circle cx="755" cy="42" r="88" fill="none" stroke="#ff4db8" strokeWidth="1.2" strokeOpacity="0.6" />

      {/* Latitude ellipses */}
      <ellipse cx="755" cy="42" rx="90" ry="26" transform="rotate(-24 755 42)" fill="none" stroke="#ff4db8" strokeWidth="1.2" strokeOpacity="0.75" />
      <ellipse cx="755" cy="42" rx="84" ry="52" transform="rotate(-24 755 42)" fill="none" stroke="#a838ff" strokeWidth="1.2" strokeOpacity="0.7" />
      <ellipse cx="755" cy="42" rx="70" ry="74" transform="rotate(-24 755 42)" fill="none" stroke="#ffd166" strokeWidth="1" strokeOpacity="0.55" />

      {/* Longitude ellipses */}
      <ellipse cx="755" cy="42" rx="24" ry="90" transform="rotate(-24 755 42)" fill="none" stroke="#ffd166" strokeWidth="1.2" strokeOpacity="0.75" />
      <ellipse cx="755" cy="42" rx="52" ry="90" transform="rotate(-24 755 42)" fill="none" stroke="#ff4db8" strokeWidth="1.2" strokeOpacity="0.7" />
      <ellipse cx="755" cy="42" rx="76" ry="90" transform="rotate(-24 755 42)" fill="none" stroke="#a838ff" strokeWidth="1.2" strokeOpacity="0.65" />
    </g>
  </svg>

  {/* Top-left HUD title matching the reference layout */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 102,
      top: 34,
      color: '#ffe8b3',
      fontSize: 16,
      letterSpacing: 1.5,
      fontWeight: 600,
    }}
  >
    TECH MODULAR UI
  </div>

  {/* Center content area where you can place your profile name, bio, or stats */}
  <div
    style={{
      display: 'flex',
      flexDirection: 'column',
      position: 'absolute',
      left: 90,
      top: 95,
      width: 620,
      height: 270,
      alignItems: 'center',
      justifyContent: 'center',
      color: '#ffffff',
    }}
  >
    <div
      style={{
        display: 'flex',
        fontSize: 38,
        fontWeight: 700,
        letterSpacing: 2,
        color: '#ffd166',
      }}
    >
      YOUR NAME / HANDLE
    </div>
    <div
      style={{
        display: 'flex',
        marginTop: 10,
        fontSize: 16,
        color: '#f5b8e6',
        letterSpacing: 1,
      }}
    >
      Full-Stack Developer • UI Designer • Open Source
    </div>
  </div>
</div>
```

```
