# Chapter 050: App Check with Firestore

## Learning goal

Firebase App Check helps protect backend resources from requests that do not come from an authorized app or device environment. This chapter explains how it complements Firestore Security Rules, how to roll it out safely, and what it does not prove.

## What App Check does

An App Check provider helps attest that requests come from an approved app or platform. The client SDK obtains an App Check token and sends it with requests to supported Firebase services. When enforcement is enabled for Firestore, requests without valid App Check tokens are rejected.

This can reduce abuse from unauthorized scripts, app impersonation, and some automated traffic. It does not guarantee that a real user is trustworthy or that a valid app cannot be abused.

## App Check is not authentication or authorization

These security layers answer different questions:

    Authentication: Who is the user?
    Security Rules: Which database operation may this user perform?
    App Check: Is the request from an attested app/device environment?

Keep Firestore Security Rules strict even after App Check is enabled. App Check does not decide which user owns a document, validate field values, or replace role checks.

## Select a provider for each platform

App Check uses provider choices appropriate to the platform, such as platform integrity services on mobile or reCAPTCHA-based providers on Web. Register the app and configure the provider for the production build. Provider availability and setup can change, so follow current platform instructions for the exact SDK.

Development and CI often need a debug provider. Treat debug tokens as secrets: restrict their access, do not ship them in production, and rotate/revoke them if exposed.

## Roll out in stages

1. Register the app and initialize the App Check SDK.
2. Release an app build that sends App Check tokens.
3. Monitor request metrics for Firestore and identify unverified or outdated clients.
4. Fix configuration issues and test debug/staging flows.
5. Enable enforcement only after valid traffic is verified.
6. Continue monitoring rejected requests and app-version adoption.

Enabling enforcement too early can break legitimate users whose app version does not send valid tokens. Plan rollout for existing installations.

## Protect the emulator and local development flow

Local development may use a debug provider or emulator-specific configuration. Keep these settings separate from production, scope debug tokens, and ensure CI does not accidentally deploy development provider settings.

## App Check limitations

- A valid app attestation does not prove a user is authorized for a record.
- App Check does not replace rate limits, abuse monitoring, or server-side validation.
- It does not prevent all automation or abuse from compromised/real clients.
- It does not make client configuration values secret.
- It does not secure Admin SDK service credentials; server IAM and secret management do that.

## Example layered protection

For a private notes app:

    App Check: accept requests from the registered application
    Firebase Auth: identify the signed-in user
    Firestore rules: permit only notes whose ownerId matches that user
    Data validation: reject unexpected fields and invalid types
    Monitoring: alert on unusual rejected traffic or usage spikes

Every layer contributes a different control.

## Exercises with answers

### Exercise 1

What kind of request does App Check help attest?

**Answer:** That a request originates from an approved app or device environment, according to the configured provider.

### Exercise 2

Does App Check replace Firestore Security Rules?

**Answer:** No. Rules still enforce user-level access and validate permitted operations.

### Exercise 3

Why monitor traffic before enabling enforcement?

**Answer:** To confirm legitimate clients are sending valid tokens and avoid rejecting older or misconfigured app versions.

### Exercise 4

Should a debug token be committed to a public repository?

**Answer:** No. Treat debug tokens as secrets and keep them restricted to development/CI as appropriate.

### Exercise 5

Does a valid App Check token prove the caller owns `users/user-7`?

**Answer:** No. Firestore rules must authenticate and authorize the caller for that document.

### Exercise 6

Can App Check prevent every abuse request from a compromised legitimate app?

**Answer:** No. It is one layer that reduces certain abuse, not a guarantee against all threats.

## Solved challenge: safe App Check rollout

**Challenge:** A production app already has users on older versions. Describe a rollout that avoids surprising legitimate users.

**Solution:** Register the production apps and integrate App Check in a new release. Configure the correct provider per platform and keep debug tokens out of release builds. Monitor Firestore App Check metrics while enforcement is off. Identify traffic from older clients and allow time for adoption; fix provider configuration problems. Once legitimate traffic is verified, enable enforcement and monitor rejected requests. Keep Security Rules and Auth ownership checks unchanged, and prepare a support path for users who cannot update.

## Chapter checklist

- [ ] I understand App Check as app/device attestation, not user authorization.
- [ ] I keep Firestore rules and authentication checks in place.
- [ ] I choose a provider appropriate to each platform.
- [ ] I monitor valid traffic before enforcing.
- [ ] I protect debug tokens and separate dev configuration from production.

## References

- [App Check with Cloud Firestore](https://firebase.google.com/docs/app-check/web/firestore)
