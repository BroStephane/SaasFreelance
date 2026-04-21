# Freelance SaaS Platform

🚀 **Stack:** Astro, TailwindCSS, Motion, Supabase, Cloudflare.

## Architecture

1. **Authentification & Sécurité (Le "Blindage")**
   - Authentification Multi-Rôles via **Supabase Auth**.
   - Protection Brute-Force avec **Cloudflare Turnstile** & Supabase.
   - Suspension Automatique & Email (Trigger + Email Auth).
   - Audit Log pour traçabilité (Trigger SQL immutable).

2. **Gestion Clientèle (CRM)**
   - Annuaire Client.
   - Vérification SIREN/SIRET avec API INSEE.
   - Préparation à l'Annuaire Centralisé PPF/PDP.

3. **Facturation & Devis**
   - Création / Signature électronique.
   - Génération PDF (côté client avec des lib. pour éviter les timeouts Serverless).
   - Préparation Factur-X B2B.

4. **Finances & Paiements**
   - Paiement Stripe via Edge Functions Supabase.
   - Dashboard & KPIs.
   - E-reporting de statuts.

5. **Communication & Documents**
   - Messagerie Instantanée RLS (Supabase Realtime).
   - Partage de documents via Buckets Privés (Signed URLs).

## Sécurité / RLS

### Exemple RLS Factures :
```sql
CREATE POLICY "Voir ses propres factures" ON factures FOR SELECT USING (auth.uid() = client_id);
```

## Démarrage Rapide

1. Installez les dépendances: `npm install`
2. Configurez le fichier `.env` ou `.env.local` à partir de `.env.example`.
3. Lancez le serveur de développement: `npm run dev`
