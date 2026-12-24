## 1.10.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 1.9.0

Fetch one app token per instance with micronaut-utility-beans 3.0.2 (secure-http-utils 3.4.0): concurrent callers share
it and it is refreshed a minute before it expires, instead of one token per concurrent request. Each instance accepts up
to 20 concurrent requests, up from App Engine's default of 10, so a normal page load stays on one instance instead of
starting new ones.

## 1.8.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1.

## 1.7.0

Trust only auth's published key set for access tokens (micronaut-utility-beans 3.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 1.6.0

Verify access tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

## 1.5.0

Update dependencies.

## 1.4.0

Fix some bugs normalizing some pairs.

## 1.3.0

Update some dependencies and route http -> https

## 1.2.0

Upgrade to Micronaut 5.0.0, Java 25, Gradle 9.x, and latest dependencies.

## 1.1.0

Include kraken update regarding staking and other non-standard assets. 

## 1.0.0

Update micronaut and other dependencies. Fixed an issue with alerting.

## 0.9.1

Update micronaut and other dependencies. Improved security of endpoints.

## 0.9.0

Update micronaut and add test and deploy events.

## 0.8.0

Wraps an API around trading currencies