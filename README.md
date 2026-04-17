# Curry Point - Authentic Indian Restaurant Experience

A modern Next.js web application featuring an interactive restaurant menu with Supabase backend integration.

## Features

- 🍛 **Interactive Menu Experience** - Explore dishes with beautiful visualizations and smooth animations
- 🎬 **Premium Hero Section** - Animated curry bowl with professional lighting and shadows
- 🛒 **Shopping Cart** - Add items and manage orders with Zustand state management
- 📱 **Responsive Design** - Mobile-friendly interface with Tailwind CSS
- 🗄️ **Database Integration** - Supabase for menu and order management
- ⚡ **Next.js 14** - Latest React framework with server components
- 🎨 **Professional Animations** - Smooth rotations, floating effects, and transitions.

## Project Structure

```
curry-point/
├── app/
│   ├── page.jsx          # Home (landing with hero)
│   ├── menu/page.jsx     # Menu page
│   ├── cart/page.jsx     # Cart page
│   └── layout.jsx        # Root layout
│
├── components/
│   ├── Navbar.jsx        # Navigation bar with cart
│   ├── Hero3D.jsx        # Premium hero section
│   ├── CurryBowl.jsx     # Model component
│   ├── FoodCard.jsx      # Food item card
│   ├── CartSidebar.jsx   # Cart sidebar widget
│
├── lib/
│   ├── supabase.js       # Supabase client & queries
│   ├── store.js          # Zustand cart state management
│   ├── modelUtils.js     # Model utilities
│   ├── heroConfig.js     # Hero section configuration
│
├── public/
│   ├── models/           # Food models (.glb files)
│   └── images/           # Static images
│
├── styles/
│   └── globals.css       # Global styles with animations
│
├── HERO_3D_GUIDE.md      # Detailed hero documentation
└── package.json          # Dependencies
```

## Getting Started

### Prerequisites

- Node.js 16+
- npm or yarn

### Installation

1. Clone the repository
   ```bash
   git clone <repository-url>
   cd curry-point
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Set up environment variables
   ```bash
   cp .env.local.example .env.local
   ```
   Update `.env.local` with your Supabase credentials:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. Run the development server
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Building for Production

```bash
npm run build
npm start
```

## Technologies Used

- **Frontend Framework**: Next.js 14
- **UI Components**: React 18
- **Styling**: Tailwind CSS
- **Graphics**: Three.js, @react-three/fiber, @react-three/drei
- **State Management**: Zustand
- **Backend**: Supabase
- **Database**: PostgreSQL (via Supabase)

## Development Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Modern Food Menu UI

The menu system features a beautiful, responsive food display with advanced filtering and search:

### Features
🎨 **Premium Grid Layout** - Responsive 1-3 column design  
🖼️ **Image Support** - High-quality food images with emoji fallback  
🔍 **Smart Search** - Real-time dish and ingredient search  
🏷️ **Category Filters** - Browse by dish type (Curries, Rice, Breads, etc.)  
⭐ **Ratings & Reviews** - Star ratings and review counts  
🌟 **Bestseller Badges** - Highlight customer favorites  
🌶️ **Spicy Indicators** - Mark dishes with heat levels  
📊 **Dietary Info** - Show Vegetarian, Vegan, Gluten-Free options  

### Menu Page Structure
- Hero section with gradient background
- Sticky search bar and category filters
- Responsive food card grid
- Results counter and empty state
- Loading animation
- Call-to-action footer

### Sample Menu Data
18 authentic Indian dishes included for demo:
- Curries (Butter Chicken, Tikka Masala, etc.)
- Rice (Biryani, Vegetable Biryani)
- Starters (Samosas, Chicken Tikka)
- Tandoor specialties
- Breads (Naan, Garlic Naan)
- Sides

See [MENU_UI_GUIDE.md](./MENU_UI_GUIDE.md) for customization details.

## Hero Section

The `Hero3D` component provides a premium, interactive hero section with:

### Features
✨ **Rotating Curry Bowl** with smooth animations
🎬 **Professional Multi-Layer Lighting** with shadows
🎨 **Responsive Design** for all devices
🖱️ **Interactive Controls** - drag to rotate models
🎭 **Premium Typography** with gradient effects  

### Quick Usage
```jsx
import Hero3D from '@/components/Hero3D'

export default function Home() {
  return <Hero3D />
}
```

### Customization
See [HERO_3D_GUIDE.md](./HERO_3D_GUIDE.md) for:
- Adding custom GLB models
- Adjusting lighting and shadows
- Customizing animations
- Responsive behavior configuration

### Using Custom Models
1. Add your GLB file to `public/models/`
2. Update the model path in `CurryBowl.jsx`
3. Adjust scale, position, and lighting as needed

Example:
```jsx
useGLTF.preload('/models/curry-bowl.glb')
const { scene } = useGLTF('/models/curry-bowl.glb')
```

## Database Setup

The application uses Supabase PostgreSQL. Create the following tables:

### menu_items
```sql
CREATE TABLE menu_items (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  category_id INTEGER REFERENCES categories(id),
  emoji VARCHAR(10),
  dietary TEXT[],
  created_at TIMESTAMP DEFAULT NOW()
);
```

### categories
```sql
CREATE TABLE categories (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Performance Optimization

- ✅ Server-side rendering with Next.js
- ✅ Optimized geometries with proper disposal
- ✅ Shadow mapping at 2048x2048 resolution
- ✅ Image optimization with Next.js Image component
- ✅ CSS animations for smooth 60fps performance

## Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

## Future Enhancements

- [ ] User authentication system
- [ ] Order history and tracking
- [ ] Payment integration (Stripe)
- [ ] Customer reviews and ratings
- [ ] Favorites/wishlist feature
- [ ] Advanced search and filters
- [ ] Admin dashboard for menu management
- [ ] Real-time order notifications
- [ ] Mobile app version

## License

MIT License - feel free to use this project for your own purposes.

## Support

For issues and questions, please create an issue in the repository.

## Resources

- [Next.js Documentation](https://nextjs.org/)
- [Three.js Documentation](https://threejs.org/docs/)
- [React Three Fiber](https://docs.pmnd.rs/react-three-fiber/)
- [Drei Helpers](https://github.com/pmndrs/drei)
- [Tailwind CSS](https://tailwindcss.com/)
- [Supabase Documentation](https://supabase.com/docs)
