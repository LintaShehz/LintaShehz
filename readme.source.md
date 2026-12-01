```aura
<div
  style={{
    display: 'flex',
    position: 'relative',
    width: 800,
    height: 520,
    background: '#03070b',
    overflow: 'hidden',
  }}
>
  <style>{`
    @keyframes pulse { 0%,100% { opacity: .35 } 50% { opacity: 1 } }
    @keyframes runX  { from { transform: translateX(0) }  to { transform: translateX(600px) } }
    @keyframes runXr { from { transform: translateX(0) }  to { transform: translateX(-600px) } }
    @keyframes runY  { from { transform: translateY(0) }  to { transform: translateY(340px) } }
    @keyframes runYr { from { transform: translateY(0) }  to { transform: translateY(-340px) } }
    @keyframes scan  { 0% { transform: translateY(0); opacity: 0 } 10% { opacity: .5 } 90% { opacity: .5 } 100% { transform: translateY(430px); opacity: 0 } }
    @keyframes edge  { 0%,100% { opacity: .7 } 50% { opacity: 1 } }

    #bar0,#bar1,#bar2,#bar3,#bar4,#bar5 { animation: pulse 2.4s ease-in-out infinite }
    #bar1 { animation-delay: .4s } #bar2 { animation-delay: .8s }
    #bar3 { animation-delay: 1.2s } #bar4 { animation-delay: 1.6s } #bar5 { animation-delay: 2s }

    #runTop    { animation: runX  3s   linear infinite }
    #runBottom { animation: runXr 3.4s linear infinite }
    #runLeft   { animation: runY  3.6s linear infinite }
    #runRight  { animation: runYr 4s   linear infinite }
    #scan      { animation: scan  4s   linear infinite }
    #edge0,#edge1,#edge2,#edge3 { animation: edge 2.8s ease-in-out infinite }
    #edge1 { animation-delay: .7s } #edge2 { animation-delay: 1.4s } #edge3 { animation-delay: 2.1s }
  `}</style>

  {/* soft cyan atmosphere inside the frame */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 40,
      top: 40,
      width: 720,
      height: 440,
      background: 'radial-gradient(ellipse at center, rgba(0,229,255,0.07) 0%, rgba(0,0,0,0) 70%)',
    }}
  />

  {/* outer frame */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 20,
      top: 20,
      width: 760,
      height: 480,
      border: '2px solid #aef6ff',
      boxShadow: '0 0 16px 2px rgba(0,229,255,0.85), inset 0 0 30px rgba(0,229,255,0.35)',
    }}
  />

  {/* inner frame */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 32,
      top: 32,
      width: 736,
      height: 456,
      border: '1px solid rgba(0,229,255,0.55)',
    }}
  />

  {/* corner cut-outs (rotated squares in the background colour) */}
  {[
    [20, 20], [780, 20], [20, 500], [780, 500],
  ].map(([x, y], i) => (
    <div
      key={i}
      style={{
        display: 'flex',
        position: 'absolute',
        left: x - 39.5,
        top: y - 39.5,
        width: 79,
        height: 79,
        background: '#03070b',
        transform: 'rotate(45deg)',
      }}
    />
  ))}

  {/* glowing diagonal corner edges */}
  {[
    [20, 20, 1, 1, -45], [780, 20, -1, 1, 45], [20, 500, 1, -1, 45], [780, 500, -1, -1, -45],
  ].map(([x, y, dx, dy, rot], i) => (
    <div
      key={i}
      id={`edge${i}`}
      style={{
        display: 'flex',
        position: 'absolute',
        left: x + dx * 28 - 39.5,
        top: y + dy * 28 - 1.5,
        width: 79,
        height: 3,
        background: '#c9faff',
        boxShadow: '0 0 12px 3px rgba(0,229,255,0.95)',
        transform: `rotate(${rot}deg)`,
      }}
    />
  ))}

  {/* neon block lights on the frame (pulsing) */}
  {[
    [110, 15, 90, 10], [600, 15, 70, 10], [340, 495, 120, 10],
    [120, 495, 70, 10], [610, 495, 80, 10], [775, 210, 10, 80],
  ].map(([l, t, w, h], i) => (
    <div
      key={i}
      id={`bar${i}`}
      style={{
        display: 'flex',
        position: 'absolute',
        left: l,
        top: t,
        width: w,
        height: h,
        background: 'linear-gradient(90deg, #00e5ff, #e6ffff, #00e5ff)',
        boxShadow: '0 0 14px 4px rgba(0,229,255,0.9)',
      }}
    />
  ))}

  {/* light pulses travelling around the frame */}
  <div
    id="runTop"
    style={{
      display: 'flex', position: 'absolute', left: 80, top: 18, width: 90, height: 4,
      background: 'linear-gradient(90deg, rgba(0,229,255,0), #ffffff, rgba(0,229,255,0))',
      boxShadow: '0 0 12px 3px rgba(0,229,255,0.9)',
    }}
  />
  <div
    id="runBottom"
    style={{
      display: 'flex', position: 'absolute', left: 630, top: 498, width: 90, height: 4,
      background: 'linear-gradient(90deg, rgba(0,229,255,0), #ffffff, rgba(0,229,255,0))',
      boxShadow: '0 0 12px 3px rgba(0,229,255,0.9)',
    }}
  />
  <div
    id="runLeft"
    style={{
      display: 'flex', position: 'absolute', left: 18, top: 80, width: 4, height: 90,
      background: 'linear-gradient(180deg, rgba(0,229,255,0), #ffffff, rgba(0,229,255,0))',
      boxShadow: '0 0 12px 3px rgba(0,229,255,0.9)',
    }}
  />
  <div
    id="runRight"
    style={{
      display: 'flex', position: 'absolute', left: 778, top: 420, width: 4, height: 90,
      background: 'linear-gradient(180deg, rgba(0,229,255,0), #ffffff, rgba(0,229,255,0))',
      boxShadow: '0 0 12px 3px rgba(0,229,255,0.9)',
    }}
  />

  {/* tech tick marks along the top inside edge */}
  {Array.from({ length: 24 }).map((_, i) => (
    <div
      key={i}
      style={{
        display: 'flex',
        position: 'absolute',
        left: 230 + i * 14,
        top: 36,
        width: 2,
        height: i % 4 === 0 ? 11 : 5,
        background: 'rgba(0,229,255,0.55)',
      }}
    />
  ))}

  {/* scanning line inside the frame */}
  <div
    id="scan"
    style={{
      display: 'flex', position: 'absolute', left: 36, top: 40, width: 728, height: 2,
      background: 'linear-gradient(90deg, rgba(0,229,255,0), rgba(0,229,255,0.9), rgba(0,229,255,0))',
    }}
  />

  {/* centre slot: put your own content here */}
  <div
    style={{
      display: 'flex',
      position: 'absolute',
      left: 0,
      top: 0,
      width: 800,
      height: 520,
      alignItems: 'center',
      justifyContent: 'center',
      color: '#aef6ff',
      fontSize: 22,
      letterSpacing: 8,
      textShadow: '0 0 12px rgba(0,229,255,0.9)',
    }}
  >
    SYSTEM ONLINE
  </div>
</div>
</div>
```

