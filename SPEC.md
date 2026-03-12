# Motor Parts Web - Specification Document

## Project Overview
- **Project Name**: Motor Parts Web
- **Type**: E-commerce web application
- **Core Functionality**: A dual-interface platform where sellers can create stores and list products, while users can browse stores and compare prices
- **Target Users**: Motor parts sellers and buyers

## UI/UX Specification

### Layout Structure
- **Header**: Fixed navigation with logo and user info
- **Main Content**: Dynamic based on current page
- **Footer**: Contact info and copyright

### Responsive Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

### Visual Design

#### Color Palette
- **Primary**: #1a1a2e (Dark navy)
- **Secondary**: #16213e (Deep blue)
- **Accent**: #e94560 (Coral red)
- **Success**: #00d9a5 (Mint green)
- **Background**: #0f0f1a (Dark background)
- **Card Background**: #1f1f3a (Dark purple-gray)
- **Text Primary**: #ffffff
- **Text Secondary**: #a0a0b0

#### Typography
- **Headings**: 'Outfit', sans-serif (bold, modern)
- **Body**: 'DM Sans', sans-serif
- **Font Sizes**:
  - H1: 2.5rem
  - H2: 2rem
  - H3: 1.5rem
  - Body: 1rem
  - Small: 0.875rem

#### Spacing System
- Base unit: 8px
- Padding: 16px, 24px, 32px
- Margins: 8px, 16px, 24px, 32px

#### Visual Effects
- Card shadows: 0 8px 32px rgba(233, 69, 96, 0.1)
- Hover transitions: 0.3s ease
- Button hover: scale(1.02) with glow effect
- Smooth page transitions

### Components

#### Login Page
- Centered card with logo
- Two large choice buttons (Seller/User)
- Animated gradient background

#### Seller Dashboard
- Store creation form
- Product management section
- Contact info form with Google Maps integration
- Store preview card

#### User Dashboard
- Store browser with search
- Product cards with images
- Price comparison modal
- Filter sidebar

## Functionality Specification

### Core Features

#### Login System
- Two login options: Seller or User
- Form validation
- Session storage for login state

#### Seller Features
1. **Store Creation**
   - Store name input
   - Store description (textarea)
   - Store logo/image upload
   
2. **Product Management**
   - Add products with:
     - Product name
     - Price
     - Description
     - Image upload
   - Edit/delete products
   - View all products

3. **Contact Information**
   - Address text input
   - Location picker (Google Maps embed)
   - Phone/email info
   - Business hours

#### User Features
1. **Browse Stores**
   - View all seller stores
   - Search by store name
   - Filter by category

2. **Product Browsing**
   - View products in each store
   - Product details modal
   - Image gallery

3. **Price Comparison**
   - Compare same product across stores
   - Sort by price
   - Show best deal

### Data Handling
- LocalStorage for data persistence
- JSON structure for stores and products

## Acceptance Criteria
1. ✅ Login page shows seller/user choices
2. ✅ Seller can create store with name, description
3. ✅ Seller can add products with name, price, description, image
4. ✅ Seller can add contact info and location (Google Maps)
5. ✅ User can browse stores and products
6. ✅ User can compare prices across stores
7. ✅ Responsive design works on all devices
8. ✅ Data persists in localStorage
