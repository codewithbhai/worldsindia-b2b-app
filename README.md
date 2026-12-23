# WorldsIndia

WorldsIndia is a B2B marketplace app for Android. Buyers search for products and companies and send enquiries. Suppliers manage their company profile, products and leads.

**Google Play:** [worldsindia](https://play.google.com/store/apps/details?id=app.worldsindia.wi)

## Features

**For buyers**
- Browse categories and sub-categories
- Search products and companies
- View product details and send an enquiry
- Post a buying requirement
- Call a contact from the app

**For suppliers**
- Step-by-step sign up, login and password reset
- Company profile with business, bank and statutory details
- Add, edit and delete products
- Catalogue and photo gallery
- Latest buy leads, purchased leads and lead history
- Product and contact enquiries
- Invoice list
- Account deletion from the app

## Tech stack

- **Languages:** Java, Kotlin
- **UI:** XML layouts, View Binding, Material Components, Lottie, Shimmer
- **Networking:** Retrofit, OkHttp, Gson
- **Images:** Glide
- **Other:** SharedPreferences, Google Play in-app updates

## Architecture

- Screens are built with Activities and Fragments.
- One Retrofit service holds all API calls.
- Kotlin data classes describe API requests and responses.
- RecyclerView adapters send clicks back to the screen through listener interfaces.

## Screenshots

Screenshots are on the [Google Play page](https://play.google.com/store/apps/details?id=app.worldsindia.wi).

## Source code

The source code is private. I can explain the design and my work on this app in an interview.
