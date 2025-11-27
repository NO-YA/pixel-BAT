# pixel-BAT

- The bat is built using an inline 16x16 `svg` inside `.sprite-box` to emulate a pixel-art sprite (scaled up via CSS) so the silhouette looks like an 8/16-bit game sprite.
- The wings are animated with a stepped keyframe animation (`steps(3)`) to create discrete sprite frames (NES-like pixel animation).
 - The sprite now contains more defined features:
	 - Ears above the head (2px each), white eyes and darker pupils, and 1px white fangs for expression.
	 - Subtle wing shading via additional rectangle pixels for depth.
	 - Pupils blink on a slow cycle creating a cute ‘blink’ animation.
	 - The sprite uses a higher-resolution vector SVG, smoother wing flapping, and a bobbing motion to resemble modern Nintendo Switch game sprites (smoother animations and shading).
- If you prefer to pause animations for testing, hover over the bat to pause (or enable `prefers-reduced-motion`).
