# tiersitters.at

Die führende Plattform für vertrauenswürdige Tierbetreuung in Österreich.

## Übersicht

tiersitters.at verbindet Tierbesitzer mit verifizierten Tiersittern in ganz Österreich. Die Plattform bietet sichere Zahlungen über Stripe mit Escrow-Funktion, Echtzeit-Chat, tägliche Foto-Updates und ein umfassendes Bewertungssystem.

## Tech Stack

- **Frontend:** Next.js 13 (App Router), TypeScript, Tailwind CSS, shadcn/ui
- **Backend:** Supabase (PostgreSQL, Auth, Storage, Realtime)
- **Zahlungen:** Stripe (mit Escrow über Stripe Connect)
- **Deployment:** Vercel (Frontend), Supabase (Backend)

## Features

### Für Tierbesitzer
- Suche nach Tiersittern mit umfangreichen Filtern
- Verifizierte Sitter-Profile mit Bewertungen
- Sicherer Buchungsprozess mit Vertragsabschluss
- Echtzeit-Chat mit Sittern
- Tägliche Foto-Updates bei Übernachtungen
- Sichere Zahlung mit Käuferschutz

### Für Tiersitter
- Eigenes Profil mit Leistungen und Preisen
- Verfügbarkeitskalender
- Verifizierung durch Ausweis und Führungszeugnis
- Automatische Auszahlung nach Job-Bestätigung
- Bewertungssystem
- 85% des Buchungspreises (15% Plattformgebühr)

### Sicherheit & Vertrauen
- Verifizierung aller Tiersitter (Ausweis + optional polizeiliches Führungszeugnis)
- Escrow-Zahlung über Stripe
- DSGVO-konform
- Österreichische Rechtstexte (AGB, Datenschutz)
- Row Level Security (RLS) in der Datenbank

## Setup

### Voraussetzungen

- Node.js 18+ und npm
- Supabase Account
- Stripe Account

### 1. Repository klonen

\`\`\`bash
git clone <repository-url>
cd pfotenpaten
npm install
\`\`\`

### 2. Supabase Setup

1. Erstellen Sie ein neues Projekt auf [supabase.com](https://supabase.com)
2. Führen Sie die SQL-Migration aus:
   - Öffnen Sie den SQL-Editor in Supabase
   - Kopieren Sie den Inhalt der Migration aus den Supabase-Migrationen
   - Führen Sie die Migration aus

3. Konfigurieren Sie die Authentication:
   - Navigieren Sie zu Authentication > Settings
   - Aktivieren Sie Email/Password Auth
   - Deaktivieren Sie Email-Bestätigung (für MVP)
   - Konfigurieren Sie Redirect URLs

### 3. Stripe Setup

1. Erstellen Sie einen Account auf [stripe.com](https://stripe.com)
2. Aktivieren Sie Stripe Connect für Marketplace-Funktionalität
3. Konfigurieren Sie Webhooks:
   - Endpoint: `https://ihr-domain.com/api/webhooks/stripe`
   - Events: `payment_intent.succeeded`, `payment_intent.payment_failed`, `account.updated`

### 4. Environment Variables

Kopieren Sie `.env.example` zu `.env.local` und füllen Sie die Werte aus:

\`\`\`bash
cp .env.example .env.local
\`\`\`

Erforderliche Variablen:
- `NEXT_PUBLIC_SUPABASE_URL`: Ihre Supabase Project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Supabase Anon Key
- `SUPABASE_SERVICE_ROLE_KEY`: Supabase Service Role Key
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`: Stripe Publishable Key
- `STRIPE_SECRET_KEY`: Stripe Secret Key
- `STRIPE_WEBHOOK_SECRET`: Stripe Webhook Secret

### 5. Entwicklungsserver starten

\`\`\`bash
npm run dev
\`\`\`

Die Anwendung ist nun unter [http://localhost:3000](http://localhost:3000) erreichbar.

### 6. Admin-Benutzer erstellen

Nach der ersten Registrierung können Sie einen Benutzer zum Admin machen:

\`\`\`sql
UPDATE profiles
SET is_admin = true
WHERE email = 'ihre-admin@email.at';
\`\`\`

## Deployment

### Netlify (Empfohlen)

1. Verbinden Sie Ihr Repository mit Netlify
2. Build-Einstellungen (werden automatisch aus `netlify.toml` gelesen):
   - Build command: `npm run build`
   - Publish directory: `.next`
3. Konfigurieren Sie die Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
   - `STRIPE_SECRET_KEY`
   - `STRIPE_WEBHOOK_SECRET`
   - `NEXT_PUBLIC_APP_URL` (Ihre Netlify Domain)
4. Deploy

### Vercel (Alternative)

1. Verbinden Sie Ihr Repository mit Vercel
2. Konfigurieren Sie die Environment Variables
3. Deploy

### Supabase

Supabase wird automatisch gehostet. Stellen Sie sicher, dass Ihre Produktions-Environment-Variables korrekt sind.

## Projektstruktur

\`\`\`
pfotenpaten/
├── app/                      # Next.js App Router
│   ├── auth/                 # Authentication pages
│   ├── dashboard/            # Dashboard
│   ├── suche/               # Sitter search
│   ├── sitter/              # Sitter detail pages
│   ├── onboarding/          # User onboarding
│   └── page.tsx             # Landing page
├── components/
│   ├── layout/              # Header, Footer
│   └── ui/                  # shadcn/ui components
├── lib/
│   ├── supabase/           # Supabase client
│   ├── context/            # React contexts
│   └── types/              # TypeScript types
└── public/                  # Static assets
\`\`\`

## Datenbank Schema

Haupttabellen:
- `profiles`: Benutzerprofile (erweitert auth.users)
- `pets`: Haustiere der Tierbesitzer
- `sitter_profiles`: Erweiterte Profile für Tiersitter
- `sitter_services`: Leistungen und Preise der Sitter
- `sitter_availability`: Verfügbarkeitskalender
- `bookings`: Buchungen/Aufträge
- `chats`: Chat-Räume
- `messages`: Chat-Nachrichten (Realtime)
- `reviews`: Bewertungen
- `daily_updates`: Tägliche Foto-Updates
- `reports`: Meldungen

Alle Tabellen haben Row Level Security (RLS) aktiviert.

## Sicherheit

- **RLS Policies**: Alle Daten sind durch PostgreSQL Row Level Security geschützt
- **Authentication**: Supabase Auth mit sicherer Session-Verwaltung
- **DSGVO-Konform**: Österreichisches Datenschutzrecht
- **Sichere Zahlungen**: Stripe mit PCI-Compliance
- **Escrow**: Geld wird erst nach Bestätigung freigegeben

## Wichtige Hinweise

### Österreich-spezifisch
- Postleitzahlen: 1000-9999
- Telefonnummern: +43 oder 0
- Währung: Euro (€)
- Sprache: Deutsch (de-AT)

### Rechtliches
Die Plattform benötigt:
- Gewerbeanmeldung in Österreich
- AGB nach österreichischem Recht
- Datenschutzerklärung (DSGVO)
- Impressum
- Optional: Vermittlungslizenz je nach Geschäftsmodell

### Gewerbliche Tiersitter
Tiersitter, die regelmäßig und mit Gewinnabsicht arbeiten, müssen:
- Ein Gewerbe bei der WKO anmelden
- Haftpflichtversicherung abschließen
- Eventuell den Sachkundenachweis erbringen

Links dazu sollten auf der Plattform bereitgestellt werden.

## Support

Für Support und Fragen:
- E-Mail: support@tiersitters.at
- Dokumentation: [Link zur Docs]

## Lizenz

Proprietary - Alle Rechte vorbehalten

## Autoren

Entwickelt für den österreichischen Markt.
