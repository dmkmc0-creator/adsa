# Design Guidelines: Find Your Pet - Pokemon-Style Virtual Pet Platform

## Design Approach

**Reference-Based Approach**: Drawing inspiration from Pokemon games, Tamagotchi, and modern pet collection games (Axie Infinity, Neopets). Creating a playful, engaging gaming experience with vibrant visuals and clear feedback systems.

## Core Design Principles

1. **Playful Gaming Aesthetic**: Colorful, friendly, Pokemon-inspired interface with rounded corners and card-based layouts
2. **Clear Visual Feedback**: Every action (feeding, training, leveling) provides immediate visual response
3. **Progress Visibility**: Stats and progression always clearly displayed
4. **Emotional Connection**: Design that encourages attachment to virtual pets

## Typography

**Font Families**: 
- Headings: 'Press Start 2P' or 'Fredoka One' (playful gaming feel)
- Body: 'Poppins' or 'Inter' (clean, readable)

**Hierarchy**:
- Page titles: text-4xl to text-5xl, font-bold
- Section headers: text-2xl to text-3xl, font-semibold  
- Pet names: text-xl, font-bold
- Stats/labels: text-sm, font-medium
- Body text: text-base

## Layout System

**Spacing Units**: Use Tailwind units of 2, 4, 6, 8, and 12 consistently
- Component padding: p-6 to p-8
- Section spacing: py-12 to py-16
- Card gaps: gap-6
- Button padding: px-6 py-3

**Grid System**: 
- Pet selection: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Stats dashboard: Two-column layout (pet display + stats panel)
- Responsive: Mobile-first, stack to single column on small screens

## Component Library

### Navigation
- Top navbar with logo "Find Your Pet" on left
- User profile/auth button on right
- Simple, game-style buttons with rounded corners
- Sticky header (sticky top-0)

### Hero Section (Landing Page)
**Layout**: Full-width hero with centered content, min-h-screen with gradient background
**Content**:
- Large animated title "Find Your Pet"
- Tagline: "Raise, Train, and Evolve Your Virtual Companion"
- Two CTAs: "Start Your Journey" (primary), "Learn More" (secondary)
- Preview of 3-4 pet silhouettes/cards below the fold

### Pet Display Card
**Structure**: 
- Rounded card (rounded-2xl) with shadow
- Pet image/sprite at top (large, centered)
- Pet name below image
- Level badge (position: top-right corner)
- Stats section with icons and progress bars
- Action buttons at bottom

**Stats Display**:
- HP bar: Full width, rounded progress bar (green)
- Hunger bar: Full width, rounded (orange/red gradient)
- Happiness bar: Full width, rounded (yellow/gold)
- XP progress: Full width with "X/100 XP to Level Up" text

### Action Buttons
**Primary Actions** (feeding, training):
- Large rounded buttons (rounded-full)
- Icon + text layout
- Prominent size: px-8 py-4
- Pulse animation on important actions

**Secondary Actions**:
- Smaller, outlined style
- Icon-only on mobile, icon+text on desktop

### Evolution Display
- Modal overlay when pet evolves
- Animated transformation sequence
- Before/after comparison
- Celebration effects (confetti, sparkles)
- "Congratulations!" message

### Dashboard Layout
**Main Game Area**: 
- Left panel (60%): Large pet display with interactive area
- Right panel (40%): Stats, quick actions, inventory
- Stack vertically on mobile

### Pet Selection Screen
- Grid of available pets (cards)
- Each card shows: pet preview, name, type/element, "Choose" button
- Hover effect: slight scale and shadow increase
- 6-8 starter pets to choose from

## Images

1. **Hero Image**: Fantasy landscape with colorful pet creatures - vibrant, welcoming scene. Use as full-width background with gradient overlay for text readability.

2. **Pet Sprites**: Individual pet images for each creature type - cute, colorful character designs with personality. Display prominently in pet cards and main game area.

3. **Evolution Stages**: Multiple versions of each pet showing growth stages - maintain consistent style while showing clear progression.

4. **Background Elements**: Subtle gaming textures, nature elements (grass, clouds) for immersive feel.

## Interactive Elements

### Feeding Interaction
- Click food item from inventory
- Drag to pet or click feed button
- Pet animation (eating, happy face)
- Stats update with smooth animation
- Floating "+10 XP" text feedback

### Training/Games
- Mini-game cards with preview images
- Click to launch activity
- Progress tracked with animated bars
- Rewards displayed immediately

### Level Up Sequence
- Screen flash/glow effect
- Level number animates upward
- Stats increase with counting animation
- Achievement badge appears
- Evolution trigger check

## Visual Feedback

- Hover states: Scale (1.05), shadow increase
- Active states: Scale (0.95)
- Loading: Pokeball-style spinner
- Success: Green check with bounce
- Error: Shake animation
- Progress bars: Smooth fill animations

## Mobile Optimization

- Single column layout for all screens
- Bottom navigation bar for quick actions
- Larger touch targets (min 44px)
- Pet display takes full width
- Stats stack vertically
- Simplified animations for performance