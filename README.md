# Medics Health Care E-commerce Website

This repository contains the frontend code for the Medics Health Care e-commerce platform built with Next.js, TypeScript, and Tailwind CSS.

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/onosakponomejedidiah-commits/Medics-health-care.git
   cd Medics-health-care
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env.local` file in the root of the project with the following variables:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

## Environment Variables

- `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL.
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Your Supabase anonymous key.

## Deployment

You can deploy this application to Vercel. Simply connect your GitHub repository and follow the prompts.

## Testing Webhooks

To test webhooks for payment methods:
1. Use a tool like [ngrok](https://ngrok.com/) to create a tunnel to your localhost.
2. Set the webhook URL in your payment provider settings to point to your running local server.

## Features
- Product CRUD features
- Discounts management
- Stubbed payment flows for OPay, Moniepoint, and FirstBank
- Admin protected dashboard with user roles
- Animations and color tokens for a better user experience

## SQL Schema
```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock INTEGER NOT NULL,
    image_url VARCHAR(255)
);

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER,
    product_id INTEGER,
    payment_method VARCHAR(100),
    payment_status VARCHAR(100),
    transaction_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    phone VARCHAR(15),
    is_admin BOOLEAN DEFAULT FALSE
);

-- Add other tables for Seller, Practitioner, Discounts, and more as needed.
```

## Seed Data
```sql
INSERT INTO products (name, description, price, stock, image_url) VALUES
('Product 1', 'Description for Product 1', 19.99, 100, 'placeholder_image_1.com'),
('Product 2', 'Description for Product 2', 29.99, 50, 'placeholder_image_2.com');

-- Other seed data goes here.
```

---

For more information, feel free to contact us on WhatsApp: [Chat with Us](https://wa.me/08132567072)
