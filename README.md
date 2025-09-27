# Certificate Portal

A full-stack web application for searching and downloading certificates built with Next.js and deployed on Vercel.

## Features

- 🔍 **Smart Search**: Fuzzy search functionality to find certificates by participant name
- 👀 **Certificate Preview**: View certificates before downloading
- 📥 **One-Click Download**: Download certificates directly from the browser
- 📱 **Responsive Design**: Works on desktop and mobile devices
- 🚀 **Fast Performance**: Optimized for quick loading and searching

## Local Development

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Ensure Certificate Files Exist**
   - Make sure `generated_certificates/` folder contains all certificate PNG files
   - Ensure `Copy of Final SIH certificate Templates.png` template exists
   - Verify `Untitled spreadsheet - Sheet2.csv` contains participant data

3. **Run Development Server**
   ```bash
   npm run dev
   ```

4. **Access the Application**
   Open [http://localhost:3000](http://localhost:3000) in your browser

## Deployment to Vercel

### Option 1: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   vercel --prod
   ```

### Option 2: Deploy via GitHub

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/certificate-portal.git
   git push -u origin main
   ```

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import your GitHub repository
   - Vercel will automatically detect Next.js and deploy

## File Structure

```
certificate-portal/
├── src/
│   └── app/
│       ├── api/
│       │   ├── search/route.ts      # Search API endpoint
│       │   ├── download/[filename]/ # Download API endpoint
│       │   ├── preview/[filename]/  # Preview API endpoint
│       │   └── generate/route.ts    # Certificate generation API
│       ├── components/
│       │   └── CertificateSearch.tsx # Main search component
│       ├── globals.css              # Global styles
│       ├── layout.tsx              # App layout
│       └── page.tsx                # Home page
├── generated_certificates/         # Certificate files directory
├── Copy of Final SIH certificate Templates.png # Certificate template
├── Untitled spreadsheet - Sheet2.csv # Participant data
├── python.py                       # Certificate generator script
├── package.json                    # Dependencies
├── next.config.js                  # Next.js configuration
├── tailwind.config.ts              # Tailwind CSS configuration
├── tsconfig.json                   # TypeScript configuration
└── vercel.json                     # Vercel deployment configuration
```

## API Endpoints

- `GET /api/search?search={query}` - Search for certificates
- `GET /api/download/{filename}` - Download certificate file
- `GET /api/preview/{filename}` - Preview certificate image
- `POST /api/generate` - Generate new certificates (runs Python script)

## Environment Variables

For production deployment, you may need to set:

- `PYTHON_PATH` - Path to Python executable (default: `/usr/bin/python3`)

## Technology Stack

- **Frontend**: Next.js 15, React 19, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Node.js
- **Search**: Fuse.js for fuzzy search
- **Certificate Generation**: Python with Pillow and Pandas
- **Deployment**: Vercel

## Support

For issues or questions, please check the console logs in your browser's developer tools or the Vercel function logs in your Vercel dashboard.