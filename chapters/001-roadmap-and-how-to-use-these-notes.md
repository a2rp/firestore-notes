# Chapter 001: Firestore Learning Roadmap

## Welcome

Cloud Firestore is a cloud database that stores app information as documents inside collections. You can use it from web, Android, Apple, Flutter, and server applications. This course starts with the vocabulary, then builds toward secure queries, realtime screens, and production operations.

You do not need prior database experience. Basic computer use and willingness to try small examples are enough. A little JavaScript helps with the web examples, but the core ideas apply to other programming languages too.

## What you will learn

By the end of this course, you should be able to:

- explain the document-and-collection model;
- design data around the screens and queries your app needs;
- create, read, update, and delete documents;
- query, sort, paginate, and index data;
- build realtime and offline-friendly experiences;
- use Security Rules to allow only intended reads and writes;
- test rules and app behavior with local emulators;
- use transactions, batches, and server-side functions safely;
- estimate cost and monitor a live project;
- plan backups, migrations, privacy workflows, and releases.

## How the chapters are organized

The early chapters introduce Firestore and help you create a development project. The next group teaches data modeling and everyday reads and writes. Query and index chapters follow, then realtime, offline behavior, and Security Rules.

Later chapters cover trusted backend work, reliability, performance, privacy, cost, testing, CI/CD, troubleshooting, and two guided applications. The final chapters provide practice, a review quiz, and a glossary.

The order is intentional. For example, learn how queries work before trying to write rules for those queries. Learn data ownership before building a multi-user feature.

## A good study routine

For each chapter:

1. Read the explanation once without copying code.
2. Write down the new terms in your own words.
3. Type the example into a development project and change one value.
4. Predict what should happen before running it.
5. Complete each exercise before looking at its answer.
6. Run security examples in the Emulator Suite when possible.
7. Save questions you still have and revisit them after later chapters.

Small experiments teach more than pasting a large example. If a write succeeds, inspect the stored document. If a read fails, check the project, signed-in user, query, and rules before changing permissions.

## Use a safe learning environment

Create a dedicated development Firebase project. Do not experiment against a production database containing real user data. Keep development and production project IDs distinct.

Never place a service-account private key in a browser app, mobile app bundle, public repository, or screenshot. Client apps use Firebase client SDKs and are protected by Authentication, Security Rules, and other controls appropriate to the product.

The Firebase Emulator Suite can run supported services locally. It is especially useful for trying rules, test users, and sample records without changing live data.

## Example learning project

Throughout the course, imagine a small study planner with a task collection:

    tasks
      task document
        title: "Practice Firestore queries"
        ownerId: "user-123"
        done: false

The same idea might later gain due dates, labels, reminders, and collaborators. You will learn why adding a field is easy, while choosing the right document boundaries and access rules requires planning.

## Keep examples in context

Code snippets are teaching examples, not a complete production application. A real app also needs error handling, loading states, input validation, accessibility, observability, and security tests. SDK syntax can differ between Web, Android, iOS, Flutter, and server environments; use the language-specific SDK in your project.

Exact quotas, prices, available features, and setup screens can change. Treat numerical limits in any example as illustrative unless the chapter explicitly asks you to verify the current project setting.

## Exercises with answers

### Exercise 1

You are new to databases. What should you do first: memorize every SDK method or understand collections, documents, and the app's data needs?

**Answer:** Understand the data model and the app's needs first. SDK methods make more sense when you know which documents you need to read or change.

### Exercise 2

Why should you use a development project while learning?

**Answer:** It keeps experiments, test records, and mistakes away from production users and production data.

### Exercise 3

Should you copy a code snippet into production without adapting it?

**Answer:** No. First understand it, adapt it to your SDK and data model, add error handling, and test the allowed and denied cases.

### Exercise 4

What should you try when a Firestore read returns permission denied?

**Answer:** Check which project and user are active, the document path, the query constraints, and the deployed Security Rules. Do not solve the error by allowing every request.

### Exercise 5

Why are exercise answers included?

**Answer:** They let you check your understanding after trying the problem. Reading the answer first removes the chance to practice reasoning.

## Solved challenge: make a study plan

**Challenge:** You can study for 30 minutes each day. Design a repeatable session for a chapter that includes code and Security Rules.

**Solution:**

    spend 8 minutes reading the chapter and noting key terms
    spend 10 minutes typing and modifying one example
    spend 7 minutes completing exercises before checking answers
    spend 5 minutes writing one thing learned and one open question
    run rules work in the emulator instead of the production project

If a chapter is large, split it over two sessions. Understanding and testing matter more than rushing through the list.

## Chapter checklist

- [ ] I know the broad topics covered by the course.
- [ ] I have a development project or plan to use the Emulator Suite.
- [ ] I will try exercises before reading the solutions.
- [ ] I understand that snippets need adaptation and testing.
- [ ] I will keep production credentials and real user data out of experiments.

## References

- [Cloud Firestore documentation](https://firebase.google.com/docs/firestore)
