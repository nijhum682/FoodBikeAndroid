# FoodBike Android

FoodBike is a Java Android app for food ordering and delivery in Bangladesh. Customers browse restaurants and place orders, restaurant owners manage menus and prepare orders, bikers handle deliveries, and administrators review restaurant applications. The app uses Room for local data, Cloud Firestore for shared records, and WorkManager for periodic order cleanup.

## Features by role

| Role | Main features |
| --- | --- |
| **Customer** | Search restaurants, filter by division and district, browse menus, manage a cart, choose a payment method, place and track orders, view order and refund history, review completed orders, and edit profile details. |
| **Restaurant owner** | Submit a restaurant application with location and menu details, follow its approval status, add or edit menu items, control availability, confirm or reject orders, and mark meals ready for pickup. |
| **Delivery biker** | Browse ready orders, filter available deliveries by district, view pickup and customer details, request an assignment, manage assigned deliveries, and mark them delivered. The dashboard also includes delivery history, CSV sharing, earnings, and withdrawal history. |
| **Administrator** | Review restaurant applications, approve or reject requests, manage restaurant records and menus, review recent administrative activity, and view earnings and withdrawal records. |

## Customer journey

1. **Find a restaurant.** Search by name or select a division and district, then open a restaurant to browse its menu and reviews.
2. **Build a cart.** Add menu items, adjust quantities, and review the total. A cart is associated with one restaurant at a time.
3. **Check out.** Choose cash on delivery or try the bKash or Nagad demo flow. The app generates the demo verification code locally and records the selected payment method on the order. Use test values for the mobile-payment form.
4. **Track the order.** Open the order details to see its status and, where available, cancel it. Orders move through pending, confirmed, preparing, ready, and delivered states. The app also distinguishes manual cancellation from automatic cancellation.
5. **Review the delivery.** Reopen a completed order from your history and submit a star rating and comment. Refund history displays orders that the app has marked as refunded.

## Restaurant and delivery operations

- **Restaurant onboarding.** Owners submit an application with restaurant, location, and menu details. Administrators can review the application and record a decision. Owners can follow that decision from their application list.
- **Menu and kitchen workflow.** Owners can update item prices and availability, filter incoming orders by status, confirm or reject a pending order, and mark prepared food ready for pickup.
- **Dispatch and history.** The biker interface lists ready orders and shows delivery details. Assigned orders can be marked delivered. Bikers can review delivery activity, share a CSV history, and view recorded earnings and withdrawals.
- **Demo finance records.** Checkout, refund flags, earnings, and withdrawal screens model the app's financial workflow. The bKash and Nagad forms use locally generated verification codes, so use fictional payment details in the demo.

## App behavior

| Feature | Implementation |
| --- | --- |
| Sign-in and sessions | The app routes signed-in users to a dashboard for their role. Session preferences include **Remember Me** and a 30-minute inactivity timeout for sessions without it. |
| Automatic cancellation | A periodic WorkManager task checks pending orders and cancels those over one hour old when the task runs. |
| Data and synchronization | Repositories connect the screens to Room and Cloud Firestore. Room stores local records, and Firestore holds shared records such as users, restaurants, orders, and reviews. |
| Form and list feedback | Material components show input validation, loading indicators, empty states, and confirmation dialogs. Selected lists support pull to refresh. |

## Development setup

| Requirement | Version or setting |
| --- | --- |
| IDE | Android Studio |
| Android Gradle Plugin | 8.13.2 |
| Gradle Wrapper | 8.13 |
| Gradle JDK | JDK 17 |
| Android SDK | Compile and target API 36. Minimum device API 24. |
| Application ID | `com.example.foodbikeandroid` |

1. Clone the project and open its root directory in Android Studio.

   ```bash
   git clone https://github.com/nijhum682/FoodBikeAndroid.git
   cd FoodBikeAndroid
   ```

2. Install Android SDK Platform 36 from SDK Manager and sync the Gradle project.
3. For your own Firebase environment, register an Android app with package name `com.example.foodbikeandroid`. Place that project's `google-services.json` in `app/` and configure Cloud Firestore for your test environment. See the [Firebase Android setup guide](https://firebase.google.com/docs/android/setup).
4. Select the **app** run configuration and run it on an Android emulator or device. Start with a test customer account, then use the role-specific screens to explore restaurant onboarding and delivery.

To assemble a debug APK from the project root:

| Platform | Command |
| --- | --- |
| Windows PowerShell | `.\gradlew.bat :app:assembleDebug` |
| macOS or Linux | `./gradlew :app:assembleDebug` |

## Source layout

| Path under `app/src/main/` | Responsibility |
| --- | --- |
| `java/com/example/foodbikeandroid/ui/` | Authentication, dashboards, cart, checkout, profiles, delivery, and reviews |
| `java/com/example/foodbikeandroid/data/` | Models, Room DAOs, repositories, Firestore access, cart state, and sessions |
| `java/com/example/foodbikeandroid/work/` | WorkManager scheduling and the pending-order cancellation worker |
| `res/layout/` | XML layouts for screens, lists, and dialogs |
| `res/values/` | Theme, strings, colors, and other shared resources |

## Known issue

The biker pickup screen lists orders in `READY`, while the Firestore acceptance transaction currently requires `PENDING`. A ready order can therefore appear in the list and still fail when a biker tries to accept it.
