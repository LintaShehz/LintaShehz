```aura
<div
  style={{
    display: 'flex',
    position: 'relative',
    width: 800,
    height: 400,
    alignItems: 'center',
    justifyContent: 'center',
    overflow: 'hidden',
    background: 'radial-gradient(circle at 50% 50%, #2b0a3d 0%, #0a0412 55%, #050208 100%)',
  }}
>
  {/* soft magenta glow behind the wings */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 190,
      top: 60,
      width: 420,
      height: 280,
      borderRadius: 999,
      background: 'radial-gradient(circle, rgba(255,70,210,0.55) 0%, rgba(160,40,255,0.25) 45%, rgba(0,0,0,0) 72%)',
    }}
  />

  {/* floating sparkles */}
  {[, [210, 330, 3], [640, 90, 5], [700, 250, 3],
, [560, 340, 4], [330, 40, 2], [740, 160, 2], [450, 30, 3],
  ].map(([x, y, s], i) => (
    <div
      key={i}
      style={{
        display: 'flex',
        position: 'absolute',
        left: x,
        top: y,
        width: s,
        height: s,
        borderRadius: 999,
        background: '#ffd6f7',
        boxShadow: '0 0 8px rgba(255,120,230,0.9)',
      }}
    />
  ))}

  {/* faceted crystal butterfly */}
  <svg width="420" height="360" viewBox="0 0 420 360" xmlns="http://w3.org">
    <defs>
      <linearGradient id="wingA" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stopColor="#ff9bf0" />
        <stop offset="100%" stopColor="#b02cff" />
      </linearGradient>
      <linearGradient id="wingB" x1="1" y1="0" x2="0" y2="1">
        <stop offset="0%" stopColor="#ff4fd0" />
        <stop offset="100%" stopColor="#5b14b8" />
      </linearGradient>
    </defs>

    {/* four passes: cyan + red offsets, soft outer glow halo, then main wings */}
    {[
      { dx: -3, stroke: '#00f0ff', op: 0.55, fill: false, width: 1.2 },
      { dx: 3, stroke: '#ff2a55', op: 0.55, fill: false, width: 1.2 },
      { dx: 0, stroke: '#ff7be6', op: 0.28, fill: false, width: 7 },
      { dx: 0, stroke: '#ffffff', op: 0.9, fill: true, width: 1.6 },
    ].map((layer, li) => (
      <g key={li} transform={`translate(${layer.dx} 0)`}>
        {[
          // left upper wing facets
          ['225,170 120,40 60,70', 'url(#wingA)', 0.95],
          ['225,170 60,70 40,150', '#e83cc0', 0.85],
          ['225,170 40,150 80,215', '#ff7be6', 0.8],
          ['225,170 80,215 190,230', 'url(#wingB)', 0.9],
          // left lower wing facets
          ['205,235 80,215 70,290', '#c23bff', 0.8],
          ['205,235 70,290 130,330', '#ff5fd2', 0.75],
          ['205,235 130,330 190,300', 'url(#wingB)', 0.85],
          // right upper wing (foreshortened)
          ['240,170 330,70 385,95', 'url(#wingA)', 0.7],
          ['240,170 385,95 380,160', '#9a2cf0', 0.65],
          ['240,170 380,160 300,200', '#ff6fe0', 0.6],
          // right lower wing
          ['240,235 300,215 340,270', '#c23bff', 0.6],
          ['240,235 340,270 290,320', 'url(#wingB)', 0.55],
          ['240,235 290,320 250,290', '#ff5fd2', 0.6],
        ].map(([pts, fill, op], i) => (
          <polygon
            key={i}
            points={pts}
            fill={layer.fill ? fill : 'none'}
            fillOpacity={op}
            stroke={layer.stroke}
            strokeOpacity={layer.op}
            strokeWidth={layer.width}
            strokeLinejoin="round"
          />
        ))}
      </g>
    ))}

    {/* bright highlight streak across the left wing */}
    <polygon points="70,150 215,185 70,168" fill="#ffffff" fillOpacity="0.55" />

    {/* body + antennae with layered glow */}
    <g>
      <path d="M228,110 C238,160 246,250 240,312 C232,252 226,160 228,110 Z" fill="#ff7be6" fillOpacity="0.35" stroke="#ff7be6" strokeOpacity="0.3" strokeWidth="6" />
      <path d="M228,110 C238,160 246,250 240,312 C232,252 226,160 228,110 Z" fill="#ffffff" />
      <circle cx="228" cy="104" r="10" fill="#ff7be6" fillOpacity="0.35" />
      <circle cx="228" cy="104" r="7" fill="#ffffff" />
      <path d="M225,98 C214,70 200,62 190,64" fill="none" stroke="#ffd6f7" strokeWidth="2" strokeLinecap="round" />
      <path d="M231,98 C246,72 262,66 274,70" fill="none" stroke="#ffd6f7" strokeWidth="2" strokeLinecap="round" />
    </g>
  </svg>
</div>
```
