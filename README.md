Para que el proyecto funcione debes crear el .env copiar el contenido del .env de ejemplo y poner las siguientes credenciales:

para MAILTRAP:

MAIL_MAILER=smtp
MAIL_SCHEME=null
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=18dfe4854d96f9
MAIL_PASSWORD=38de2079ab16a0
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

para Stripe:
STRIPE_KEY=pk_test_51TRZtFF4lQZCcVXlZ6kylS7lQ1TnYOHTisPrqnOmm80QKOYgdy9SavvZwsNzByG1reLndjQuloSiymMkhjBbqvOC00SP7N0neT
STRIPE_SECRET=sk_test_51TRZtFF4lQZCcVXldvJRhX8lJZjftDono3t7wJjSgNEolL3ifaABoLFxHVlyNw7nEKZpX5qVZ7vp7RevckJYOnxV00O8mLzoTO
CASHIER_CURRENCY=eur
