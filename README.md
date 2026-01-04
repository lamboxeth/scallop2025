# Underwater Interactive Experience

A modern, production-ready website featuring an immersive underwater scene with interactive marine life. Built with Next.js, React, TypeScript, and Tailwind CSS.

## Features

- **Animated Underwater Background**: Dynamic water effects with gradients, noise, light rays, and parallax movement
- **Interactive Marine Characters**: Whale sharks, manta rays, turtles, fish, jellyfish, and plants that respond to hover and click
- **Buoyancy Physics**: Smooth, natural floating motion with sine-wave patterns and ease-in-out transitions
- **Cursor Interaction**: Mouse movement subtly influences nearby elements, creating a water-like effect
- **Performance Optimized**: GPU-accelerated transforms, requestAnimationFrame-based animations, no layout thrashing
- **Responsive Design**: Scales beautifully across desktop and mobile devices
- **Accessibility**: Keyboard navigation support and ARIA labels
- **Premium UI**: Glassmorphism overlays with ocean-inspired color palette

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
# or
yarn install
```

2. Run the development server:
```bash
npm run dev
# or
yarn dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
underwater-website/
├── app/
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Main page
│   └── globals.css         # Global styles
├── components/
│   ├── UnderwaterBackground.tsx  # Animated background
│   ├── UnderwaterScene.tsx       # Scene container
│   ├── MarineCharacter.tsx       # Interactive character component
│   └── GlassmorphismUI.tsx       # UI overlays
├── hooks/
│   ├── useAnimationFrame.ts      # Animation frame hook
│   ├── useBuoyancy.ts            # Buoyancy physics hook
│   └── useCursorInteraction.ts   # Cursor interaction hook
└── package.json
```

## Key Technologies

- **Next.js 14**: React framework with App Router
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first styling
- **GSAP**: High-performance animations (available but using requestAnimationFrame for core animations)
- **Framer Motion**: Animation library (available for future enhancements)

## Animation System

The animation system uses:
- `requestAnimationFrame` for smooth 60fps animations
- GPU-accelerated CSS transforms (translate, rotate, opacity)
- Ease-in-out curves for natural motion
- Sine-wave patterns for organic floating effects

## Customization

### Adding New Marine Characters

Edit `components/UnderwaterScene.tsx` and add new `MarineCharacter` components:

```tsx
<MarineCharacter
  name="Your Character"
  x={50}        // Percentage from left
  y={50}        // Percentage from top
  width={10}    // Percentage of viewport width
  height={8}    // Percentage of viewport height
  color="#4a90a4"
  shape="fish"  // fish | whale-shark | manta-ray | turtle | jellyfish | plant
/>
```

### Adjusting Animation Parameters

Modify the `useBuoyancy` hook options:

```tsx
const { y, rotation, opacity } = useBuoyancy(initialY, {
  amplitude: 30,           // Vertical movement range
  speed: 0.001,           // Animation speed
  rotationAmplitude: 5,   // Rotation range
  opacityVariation: 0.1,  // Opacity shimmer range
})
```

## Performance Tips

- All animations use `transform` and `opacity` for GPU acceleration
- `will-change` is applied to animated elements
- Canvas-based background for efficient rendering
- Debounced resize handlers

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

MIT

