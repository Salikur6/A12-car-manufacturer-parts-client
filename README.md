# Acura Manufacturer Parts

Order car parts, pay with Stripe and check payment status.

[Website](https://car-manufacturer-65843.web.app/) · [App routes](src/App.js) · [Server repository](https://github.com/Salikur6/A12-car-manufacturer-parts-server)

- **Customers** can browse featured parts, choose a quantity, place an order and review its payment status and transaction ID in the dashboard.
- **Administrators** have separate screens for users, orders and adding products.
- The application uses Firebase for sign-in, JWTs for API access and Stripe for payments.

## Run locally

With Node.js and npm installed, run these commands from the repository root.

```sh
npm install
npm start
```

This starts the frontend only. Sign-in and data access depend on the configured Firebase project and backend API. Checkout also requires Stripe.

**Built with** React, Firebase, React Query, daisyUI and Stripe.

[Salikur Islam](https://github.com/Salikur6)
