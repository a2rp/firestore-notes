# Chapter 007: Install Firestore SDKs and Initialize an App

## What is an SDK?

An SDK is a set of libraries that helps your application communicate with Firebase. Firebase provides client SDKs for common app platforms and server libraries for trusted backend environments.

Choose the SDK that matches where code runs:

- Web app in a browser: Firebase Web SDK.
- Android app: Android Firebase SDK.
- Apple app: Firebase Apple SDK.
- Flutter app: FlutterFire plugins.
- Trusted server: a server client library or Admin SDK, with protected credentials.

Do not use server credentials inside a browser or mobile client.

## 1. Add Firebase to a web app

In a JavaScript project managed by npm, install Firebase:

    npm install firebase

Use the package manager and lockfile already selected by the project. After installation, commit the updated manifest and lockfile so other developers and CI can reproduce the dependency set.

## 2. Register the web app and get its configuration

In Firebase Console, register a web app inside the intended Firebase project. The console provides a Firebase configuration object for that app.

Example shape:

    const firebaseConfig = {
      apiKey: "public-client-config-value",
      authDomain: "study-planner-dev.firebaseapp.com",
      projectId: "study-planner-dev",
      appId: "1:123456789:web:abcdef"
    };

The values above are fake examples. Use the configuration from your own registered app. Firebase web configuration is normally visible to users, so it is not a substitute for authorization. Protect database data with Security Rules and restrict API keys for unrelated Google APIs if you use them.

## 3. Initialize Firebase once

Create a module such as src/firebase.js so the app has one place that initializes Firebase and exports service instances.

    import { initializeApp } from "firebase/app";
    import { getFirestore } from "firebase/firestore";

    const firebaseConfig = {
      apiKey: "your-project-config-value",
      authDomain: "your-project.firebaseapp.com",
      projectId: "your-project-id",
      appId: "your-web-app-id"
    };

    const app = initializeApp(firebaseConfig);
    export const db = getFirestore(app);

This example uses the modular Web SDK. Use the matching API for the SDK version in your project.

## 4. Why modular imports?

The modular SDK asks you to import the functions you use, such as collection, doc, getDoc, and query. This supports tree-shaking, which can reduce unused code in a production bundle.

    import { collection, getDocs, query, where } from "firebase/firestore";

    const tasksQuery = query(
      collection(db, "tasks"),
      where("ownerId", "==", currentUser.uid)
    );
    const result = await getDocs(tasksQuery);

Do not mix modular and older namespaced syntax randomly in the same example. Follow one SDK style and version consistently.

## 5. Add Firestore to other platforms

For Android, add the Firestore dependency through the Firebase Android BoM and follow the current Android setup for the app. For Flutter, add the cloud_firestore plugin and initialize Firebase before using it. Apple apps add the Firebase Apple SDK and configure the Firebase app during startup.

The exact setup steps and package versions change. Use the package manager and official setup instructions for the platform you're building. Do not copy a version from old notes without checking compatibility.

## 6. Server SDKs are privileged

Server client libraries and Admin SDKs typically authenticate through Google Cloud credentials and may bypass Firestore Security Rules. Their access is controlled through IAM. Code using them must still verify the end user's identity and permissions before reading or changing user data.

Example separation:

    browser client -> Firebase Web SDK -> Security Rules
    trusted backend -> Admin SDK -> IAM plus backend authorization checks

Never place an admin credential file in a public folder or mobile app.

## 7. Select a project explicitly

During development, verify the app configuration's projectId. For deployment, select the target project explicitly in environment configuration or CI. A development build should not silently default to production.

You can show the project ID in a development-only diagnostics view. Do not log passwords, ID tokens, or service credentials.

## 8. Common initialization problems

- Firebase app initialized more than once: centralize initialization or use the platform's existing-app check.
- Wrong project ID: compare app config with the Firebase Console.
- Missing dependency: install with the project package manager and rebuild.
- Firestore not enabled: create the database in the intended project.
- Permission denied: check Auth state, query shape, and deployed rules; initialization alone does not grant access.
- Version mismatch: align platform plugin versions and follow the SDK's current setup guidance.

## Exercises with answers

### Exercise 1

Which SDK should browser JavaScript use to access Firestore?

**Answer:** The Firebase Web SDK, imported from the Firebase package and initialized with the registered web app configuration.

### Exercise 2

Does the web config apiKey prove that a user may read a private document?

**Answer:** No. It identifies client configuration but does not authorize access. Use Authentication and Firestore Security Rules.

### Exercise 3

Where should Firebase initialization live in a small web app?

**Answer:** In one shared module, so all screens use the same initialized app and Firestore instance.

### Exercise 4

Why should a service-account key not be bundled into a browser app?

**Answer:** Browser assets are visible to users, and an Admin credential is highly privileged. Keep it only in a trusted server environment.

### Exercise 5

The app initializes successfully but receives permission denied on a query. Is the SDK setup necessarily broken?

**Answer:** No. Initialization only connects the client. The signed-in user, query, database path, and Security Rules may still reject the operation.

## Solved coding challenge: a shared Firestore module

**Challenge:** Create a small JavaScript module that initializes one Firebase app and exports Firestore.

**Solution:**

    import { initializeApp } from "firebase/app";
    import { getFirestore } from "firebase/firestore";

    const config = {
      apiKey: "replace-with-your-web-config",
      authDomain: "replace-with-your-auth-domain",
      projectId: "replace-with-your-project-id",
      appId: "replace-with-your-app-id"
    };

    const app = initializeApp(config);
    export const db = getFirestore(app);

Import db from this module in the application's data layer. Keep real project identifiers in the appropriate environment configuration and never add server private keys to this client module.

## Chapter checklist

- [ ] I selected an SDK for the environment where the code runs.
- [ ] I installed Firebase with the project's package manager.
- [ ] Firebase initialization is centralized.
- [ ] I know client config is not database authorization.
- [ ] Admin credentials are kept out of all client bundles.
- [ ] The intended project ID is explicit in every environment.

## References

- [Add Firebase to your app](https://firebase.google.com/docs/web/setup)
