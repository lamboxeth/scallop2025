# Quick Start Guide

## Installation

1. **Navigate to the project directory:**
   ```bash
   cd underwater-website
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   # or
   yar dev
   ```

4. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Using Your Own Underwater Illustration

If you have the actual underwater illustration image file, you can integrate it:

1. **Place your image** in the `public` folder (create it if it doesn't exist):
   ```
   public/underwater-illustration.png
   ```

2. **Update `UnderwaterScene.tsx`** to use the image as a background layer:
   ```tsx
   // Add this to UnderwaterScene.tsx
   <div 
     className="absolute inset-0 z-0"
     style={{
       backgroundImage: 'url(/underwater-illustration.png)',
       backgroundSize: 'cover',
       backgroundPosition: 'center',
       opacity: 0.3, // Adjust as needed
     }}
   />
   ```

3. **Position marine characters** to match your illustration using the `x`, `y`, `width`, and `height` props.

## Features to Try

- **Hover** over any marine creature to see it float upward
- **Click** on creatures for a more pronounced buoyancy effect
- **Move your cursor** around the screen to see subtle water-like influences
- **Resize the window** to see responsive scaling

## Performance Tips

- The site is optimized for 60fps animations
- All transforms use GPU acceleration
- Canvas rendering is optimized for high-DPI displays
- Mobile devices automatically reduce animation complexity

## Customization

See the main `README.md` for detailed customization options.

