# Moosa Invoice Pro

A professional desktop invoice generator web application built with React, TypeScript, Tailwind CSS, and pdf-lib.

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev
# Opens at http://localhost:5173
```

## 📦 Build for Production

```bash
npm run build
```

Then preview: `npm run preview`

## 🌐 Deploy to GitHub Pages (Free Hosting)

### Option A: gh-pages package (Recommended)

1. Install: `npm install --save-dev gh-pages`
2. Add to `package.json` scripts:
   ```json
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```
3. Set base path in `vite.config.ts`:
   ```ts
   export default defineConfig({
     base: '/moosa-invoice-pro/',  // your repo name
     plugins: [react(), tailwindcss()],
   })
   ```
4. Deploy: `npm run deploy`

Your app will be live at: `https://YOUR_USERNAME.github.io/moosa-invoice-pro/`

### Option B: GitHub Actions (Auto-deploy)

See `.github/workflows/deploy.yml` in the project root.

## 📁 Project Structure

```
moosa-invoice-pro/
├─ public/
│  └─ index.html
├─ src/
│  ├─ assets/          # Logo and images
│  ├─ components/      # Reusable UI components
│  │  ├─ Banner.tsx
│  │  ├─ Card.tsx
│  │  ├─ Sidebar.tsx
│  │  └─ Tooltip.tsx
│  ├─ context/         # React store (LocalStorage persistence)
│  │  └─ StoreContext.tsx
│  ├─ pages/           # Application pages
│  │  ├─ Dashboard.tsx
│  │  ├─ Invoices.tsx
│  │  ├─ InvoiceForm.tsx
│  │  ├─ Customers.tsx
│  │  ├─ Products.tsx
│  │  ├─ Payments.tsx
│  │  ├─ Reports.tsx
│  │  └─ Settings.tsx
│  ├─ templates/       # Invoice design templates
│  │  ├─ ModernMinimal.tsx
│  │  ├─ CorporateProfessional.tsx
│  │  ├─ LuxuryBlackGold.tsx
│  │  ├─ ElegantBlue.tsx
│  │  └─ ClassicBusiness.tsx
│  ├─ types/           # TypeScript interfaces
│  │  └─ index.ts
│  ├─ utils/           # Utility functions
│  │  ├─ storage.ts
│  │  ├─ generateInvoiceNumber.ts
│  │  └─ pdfGenerator.ts
│  ├─ App.tsx
│  └─ main.tsx
├─ package.json
├─ vite.config.ts
├─ tsconfig.json
└─ README.md
```

## ✨ Features

- **Dashboard** with sales stats and ApexCharts revenue chart
- **Invoice Generator** with business info, customer details, item rows (unlimited), auto-calculations
- **5 Premium Templates**: Modern Minimal, Corporate Professional, Luxury Black & Gold, Elegant Blue, Classic Business
- **PDF Generation** using pdf-lib with logo, totals, terms, and signature section
- **Invoice Management**: Search, filter by status/date/customer, edit, duplicate, delete
- **Customer Database**: Add/edit/delete, view total purchases and outstanding balance
- **Product Inventory**: Add products with SKU, category, tax rate, stock quantity
- **Payment Tracking**: Record payments (Cash, Bank, JazzCash, EasyPaisa, Card), auto-update invoice status
- **Business Settings**: Configure logo, currency, tax rate, invoice prefix, terms, etc.
- **Data Persistence**: LocalStorage (data survives page refresh)
- **Responsive Design**: Desktop-first with dark mode support
- **Reusable Components**: Card, Sidebar, Banner

## 🛠️ Technologies

- React 18 + TypeScript
- Tailwind CSS (v3)
- Lucide Icons
- ApexCharts (dashboard)
- pdf-lib (PDF generation)
- date-fns (date handling)
- react-router-dom (navigation)
- uuid (unique IDs)

## 📦 Dependencies

See `package.json` for the full list. Key dependencies:
- `react`, `react-dom`
- `react-router-dom`
- `lucide-react`
- `apexcharts`, `react-apexcharts`
- `pdf-lib`
- `date-fns`
- `classnames`
- `uuid`

## 🎨 Design

- Premium SaaS dashboard aesthetic
- White and light gray backgrounds
- Rounded cards with subtle shadows
- Consistent spacing and alignment
- Dark mode support (Tailwind `dark:` variants)
- Professional typography using Inter font

## 🔧 Customization

- Add new templates in `src/templates/`
- Modify themes in Tailwind config
- Extend storage by replacing `StoreContext` with a backend API
- Customize invoice layouts in the template components

## 📄 License

MIT
