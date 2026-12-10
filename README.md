# payments-ms · EventPass

Microservicio de **pagos con Stripe Checkout**. Escucha por NATS (`create.payment.session`) y expone por HTTP el webhook de Stripe (`POST /payments/webhook`, se usa con Hookdeck).

## Cambios respecto al repo original

- El evento `payment.succeeded` mandaba `receipUrl` (con typo) y orders-ms lo rechazaba por la validación; ahora es `receiptUrl`.
- `NATS_SERVERS` ahora se convierte en arreglo (igual que en los demás servicios) y el `NatsModule` usa `servers`.
- Al terminar el pago Stripe regresa al **front-end** (`/payment/success?orderId=...` o `/payment/cancel?orderId=...`).
- Los productos de Stripe se nombran `Boleto: <evento>`.

## Instalación

```bash
npm install
cp .env.template .env     # llena STRIPE_SECRET y STRIPE_ENDPOINTSECRET
npm run start:dev         # HTTP en el puerto 3005 + NATS
```

Webhook local con Hookdeck: `hookdeck listen 3005 stripe-to-localhost` apuntando a `/payments/webhook`.
Tarjeta de prueba: `4242 4242 4242 4242`, cualquier fecha futura y CVC.
