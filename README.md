# GharStyleLab — India's Kitchen Appliance Authority Website

> **Amazon.in Affiliate Website | Next.js 16 | TypeScript | Tailwind CSS**
> 
> The complete, production-ready codebase for an India-focused Amazon affiliate authority website in the Kitchen Appliances niche.

---

## 🇮🇳 About This Project

**GharStyleLab** is a full-featured affiliate marketing website targeting the Indian kitchen appliances market on **Amazon.in**.

**Niche:** Kitchen Appliances, Cookware & Home Essentials (India)  
**Commission Rates:** 5% Kitchen/Home | 10% Beauty/Fashion | 4.7% Health/Sports  
**Target Revenue:** ₹1,00,000–₹2,00,000/month at 1,00,000 monthly visitors

---

## 📋 Amazon.in Commission Rates (May 2026)

| Category | Rate |
|---|---|
| Apparel, Beauty, Shoes, Watches | **10%** |
| Kitchen \| Furniture \| Home | **5%** |
| Books \| Toys \| Office Products | **5%** |
| Sports \| Health \| Baby | **4.7%** |
| Electronics \| TV \| Large Appliances | **3.5%** |
| Mobile Phones | **0–1%** |

> Source: [Amazon Associates India Official Fee Schedule](https://affiliate-program.amazon.in/help/node/topic/GRXPHT8U84RAYDXZ)

---

## 🚀 Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Content:** MDX (gray-matter + next-mdx-remote)
- **Icons:** Lucide React
- **Fonts:** Inter + Outfit (Google Fonts)
- **SEO:** Next.js Metadata API, sitemap.ts, robots.ts
- **Affiliate:** Amazon.in Associates (tag: `gharstylelb-21`)

---

## 📁 Project Structure

```
gharstylelabcom/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── layout.tsx                # Root layout with metadata
│   │   ├── page.tsx                  # Homepage
│   │   ├── globals.css               # Global styles (India theme)
│   │   ├── sitemap.ts                # Auto-generated XML sitemap
│   │   ├── robots.ts                 # robots.txt
│   │   ├── affiliate-disclosure/     # FTC disclosure page
│   │   ├── blog/                     # Blog listing + article pages
│   │   ├── category/                 # Category pages
│   │   └── compare/                  # Product comparison pages
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.tsx            # Sticky header with mega-menu
│   │   │   └── Footer.tsx            # Footer with newsletter
│   │   ├── affiliate/
│   │   │   ├── ProductCard.tsx       # Product card (3 variants)
│   │   │   ├── ComparisonTable.tsx   # Side-by-side comparison
│   │   │   ├── QuickPicksTable.tsx   # Roundup quick picks
│   │   │   ├── ReviewScore.tsx       # Score bars
│   │   │   └── AffiliateDisclosure.tsx
│   │   ├── blog/
│   │   │   └── PostCard.tsx          # Blog post card (4 variants)
│   │   └── ui/
│   │       ├── Button.tsx            # Button component
│   │       ├── Badge.tsx             # Badge/pill component
│   │       └── StarRating.tsx        # Star rating display
│   │
│   ├── data/
│   │   ├── products.ts               # Indian product data (Amazon.in)
│   │   ├── categories.ts             # Category/subcategory structure
│   │   └── navigation.ts             # Header/footer nav links
│   │
│   ├── lib/
│   │   ├── utils.ts                  # INR formatting, affiliate URLs
│   │   └── mdx.ts                    # MDX content helpers
│   │
│   ├── types/
│   │   └── index.ts                  # TypeScript definitions
│   │
│   └── content/
│       └── blog/
│           └── best-mixer-grinder-india.mdx   # Sample article
│
├── RESEARCH_REPORT.md                # Full 10-phase strategy document
├── tailwind.config.js
├── next.config.ts
└── package.json
```

---

## ⚡ Getting Started

### Prerequisites
- Node.js 18.0+
- npm 9.0+

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/gharstylelabcom.git
cd gharstylelabcom

# 2. Install dependencies
npm install

# 3. Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the site.

### Build for Production

```bash
npm run build
npm run start
```

---

## 🔧 Configuration

### 1. Set Your Amazon Affiliate Tag

In `src/lib/utils.ts`, update the default affiliate tag:

```typescript
export function generateAffiliateUrl(asin: string, tag: string = "YOUR-TAG-21"): string {
  return `https://www.amazon.in/dp/${asin}?tag=${tag}`;
}
```

Also update all product URLs in `src/data/products.ts`.

### 2. Update Site URL

In `src/app/layout.tsx`:

```typescript
export const metadata: Metadata = {
  metadataBase: new URL("https://www.YOURDOMAIN.com"),
  ...
};
```

### 3. Add Google Search Console Verification

```typescript
verification: {
  google: "YOUR-VERIFICATION-CODE",
},
```

---

## 📝 Content Management

### Adding Blog Posts

Create a new `.mdx` file in `src/content/blog/`:

```mdx
---
title: "Best Air Fryer in India 2025"
excerpt: "Our top air fryer picks for Indian cooking..."
date: "2025-06-15"
author:
  name: "Your Name"
  slug: "your-slug"
category: "Air Fryer"
contentType: "roundup"
image: "/images/blog/best-air-fryer.jpg"
featured: true
---

Your content here...
```

### Adding Products

Edit `src/data/products.ts`:

```typescript
{
  id: "product-id",
  name: "Product Name",
  brand: "Brand",
  price: 4999,          // in INR
  rating: 4.3,
  reviewCount: 10000,
  image: "amazon-image-url",
  amazonUrl: "https://www.amazon.in/dp/ASIN?tag=YOUR-TAG-21",
  category: "kitchen-appliances",
  ...
}
```

---

## 🎯 Target Keywords (Top Priority)

| Keyword | Monthly Volume | Potential Earnings/Month |
|---|---|---|
| best mixer grinder in India | 165,000 | ₹8,000–₹25,000 |
| best air fryer in India | 90,500 | ₹5,000–₹15,000 |
| best water purifier in India | 74,000 | ₹10,000–₹30,000 |
| best induction cooktop India | 40,500 | ₹3,000–₹10,000 |
| best OTG oven India | 27,100 | ₹2,000–₹7,000 |

---

## 💰 Revenue Projections (India)

| Monthly Visitors | Amazon.in (5%) | Display Ads | Total (₹) |
|---|---|---|---|
| 10,000 | ₹6,000–₹15,000 | ₹1,500 | ₹7,500–₹16,500 |
| 50,000 | ₹30,000–₹75,000 | ₹8,000 | ₹38,000–₹83,000 |
| 1,00,000 | ₹60,000–₹1,50,000 | ₹20,000 | ₹80,000–₹1,70,000 |
| 5,00,000 | ₹3,00,000–₹7,50,000 | ₹1,00,000 | ₹4,00,000–₹8,50,000 |

---

## 🗺️ Deployment

### Deploy on Vercel (Recommended)

```bash
npm install -g vercel
vercel --prod
```

### Deploy on Netlify

```bash
npm run build
# Deploy the .next folder
```

### Environment Variables

Create `.env.local`:

```env
NEXT_PUBLIC_SITE_URL=https://www.yourdomain.com
NEXT_PUBLIC_AMAZON_TAG=youraffiliatetag-21
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

---

## 📊 SEO Features

- ✅ Dynamic metadata API (title, description, OG tags)
- ✅ Auto-generated XML sitemap (`/sitemap.xml`)
- ✅ robots.txt (`/robots.txt`)
- ✅ JSON-LD schema markup (WebSite, Article, Product, Review)
- ✅ Mobile-first responsive design
- ✅ Core Web Vitals optimised
- ✅ Indian locale (en-IN, INR currency)
- ✅ Affiliate disclosure (FTC compliant)

---

## 📅 Content Calendar (12 months — 300 articles)

See `RESEARCH_REPORT.md` for the complete:
- 300-article content plan
- Keyword research (500+ keywords)
- Competitor analysis (Top 20)
- Monetization strategy
- 12-month revenue roadmap
- AI content generation prompts

---

## 🤝 Contributing

Pull requests welcome. For major changes, please open an issue first.

---

## 📄 License

MIT License — free to use and modify.

---

## ⚠️ Important Legal Notes

1. **Always disclose affiliate relationships** — required by law in India and internationally
2. **Update affiliate tag** — replace `gharstylelb-21` with your actual Amazon.in tag
3. **Commission rates change** — verify current rates at [Amazon Associates India](https://affiliate-program.amazon.in)
4. **Content quality** — ensure all product claims are accurate and tested

---

*Built with ❤️ for Indian homes — GharStyleLab*
