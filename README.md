# VYDRIO — AI Creator Resource Marketplace

Premium dark storefront starter built with React + Vite. It includes:
- Responsive storefront and category/search filters
- Product detail modal
- Supabase email/password sign-up and sign-in
- Customer library showing paid purchases
- Signed download links from a PRIVATE Supabase Storage bucket
- Supabase SQL schema with Row Level Security

## Important launch status

This is a functional storefront starter, not a finished live commerce operation.
- Demo products are sample listings and sample prices.
- Checkout buttons are intentionally not wired until you select a payment provider.
- Purchases must be created by a trusted, verified payment webhook or admin process. Never let the browser mark an order as paid.
- The sample app does not include an admin dashboard.
- Replace demo images, product descriptions, prices, policies and contact details before launch.

## Requirements

Node.js 20+ and npm.

## Run locally

1. Extract the ZIP.
2. Open a terminal in the `vydrio-marketplace` folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Add your Supabase project URL and publishable/anon key.
6. Run `npm run dev`.

Without Supabase credentials, the storefront runs in preview mode; account and download actions are disabled.

## Supabase setup

1. Create a Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Authentication > Providers, enable Email.
4. In Authentication > URL Configuration, add your local URL and deployed Cloudflare Pages URL to allowed redirect URLs.
5. Copy Project URL and publishable key into `.env.local`.
6. Add products to `public.products` using the Supabase Table Editor.
7. Upload downloadable files to the PRIVATE `digital-products` bucket. Use the path `<product-uuid>/filename.zip`.
8. Add that path to the product's `storage_path` field.

### Product record example

```sql
insert into public.products
(name, slug, category, platform, description, price, currency, image_url, badge, features, storage_path, active)
values
('Documentary Director Skill', 'documentary-director-skill', 'AI Skills',
 'Claude', 'A reusable documentary planning and scripting skill.',
 499, 'INR', 'https://your-image-url.example/cover.jpg', 'NEW',
 '["SKILL.md file","Installation guide PDF","Example workflow"]'::jsonb,
 'REPLACE-WITH-PRODUCT-UUID/documentary-skill.zip', true);
```

For the file path, use the UUID generated for that product. You can create the product first, copy its UUID, then upload the file into that UUID folder.

## Payment integration — required before taking real orders

Choose a payment provider that supports your business, country, digital goods and desired payment methods. Create a checkout product/link for each product and save its URL in `checkout_url`. The frontend currently shows a checkout placeholder if this field is empty.

For automatic account downloads, your provider must notify a trusted backend webhook after payment. The webhook must:
1. Verify the provider's signature using a secret stored server-side.
2. Confirm the payment is successful and amount/currency/product match.
3. Map the checkout to the signed-in customer's Supabase user ID.
4. Insert a `public.purchases` row using a server-side service-role key.
5. Be idempotent using the unique `payment_reference`.

Never put the Supabase service-role key or payment secret in any `VITE_` variable or frontend code. The SQL intentionally does not allow customers to create their own purchase records.

Until this webhook is built and tested, use the site as a catalogue/preview and do not promise automatic delivery.

## Deploy to Cloudflare Pages

1. Push this folder to a GitHub repository.
2. In Cloudflare Dashboard, open Workers & Pages > Create > Pages > Connect to Git.
3. Select your GitHub repository.
4. Build command: `npm run build`
5. Build output directory: `dist`
6. Add environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
7. Deploy. Cloudflare provides a `*.pages.dev` address.
8. Add the deployed address to Supabase Authentication > URL Configuration.
9. Test sign-up, sign-in, product listing, a test purchase flow and protected downloads.

## Security checklist before launch

- Keep the Storage bucket private.
- Keep RLS enabled on all customer/order tables.
- Never expose service-role keys or payment secrets in frontend variables.
- Do not create purchase records from browser code.
- Verify payment webhooks and prevent duplicate fulfilment.
- Test that user A cannot download user B's products.
- Add privacy policy, terms, refund policy, support contact and accurate licences.
- Confirm compatibility and redistribution rights for every product.
