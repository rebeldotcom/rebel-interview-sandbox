This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Questions in a Live Coding Session
When a candidate is given this repo as a sekelton for a NextJs application, here is a suggested ordered list of 10 exercises to solve in a live session. We expect a candidate to implement them live:

1. Display the products on the screen
  ```Javascript
  <div>
    {products.map((product) => (
      <li key={product.id} className="mb-4">
        <h3 className="font-semibold">{product.title}</h3>
      </li>
    ))}
  </div>
  ```
1. Show them in a grid
  ```Javascript
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
  ```
  ```CSS
    display: grid;
    grid-template-columns: 200px 1fr 1fr; /* Three columns: one fixed, two flexible */
    grid-template-rows: auto 100px;        /* Two rows: one sized to content, one fixed */
    gap: 10px;
  ```
1. Let users select and deselect products
  ```Javascript
    <div key={product.id}
        onClick={() => setSelectedProduct(product.id)}
        className={`border
        ${selectedProduct == product.id ? 'bg-blue-200' : 'bg-white'}`}>
  ```
1. Add a button to add selected products to a cart in memory
2. Show a summary box for added cart items
3. Add a text input to filter visible products
4. Show the total price
5. Calculate tax
6. Let users change item quantities in the cart summary
7.  Let users remove items from the cart summary
