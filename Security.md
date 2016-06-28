# Security concerns

There are two fundamental aspects to be considered with respect to addressing security concerns in environments where they arise.

1. Users access the test session management app.
1. The test execution service (TES) accesses a secured SUT (the resource server) on behalf of some user.

In the second case a user must grant access to the TES using some kind of delegated authorization mechanism.

