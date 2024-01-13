# Overview
We are planning a major version upgrade to the Uber android repository to enable single sign on using the Uber account. The development will be done on a new tree 2.x and the versioning will be done in the package name as such.

# Repository changes
We will rename the repo to uber-android-sdk, to reflect a wholistic view of this repository. It will be used for auth, rides and any other future usages will be added as separate modules.
The UberRides framework within the SDK can keep the same name. core-android module will be replaced by an uber-auth module that will host the auth specific functionality defined in this doc.
W.r.t any package managers used by developers to point to this repository, the transition should be seamless because GitHub handles redirects. 

# Timeline for changes
We will be deprecating the rides-java-repository and move/re-write some of the core components from java repo to the android repo. Kotlin and coroutines will be used for development. The plan is to make this new SDK ready for adoption by mid 2024. 
We will stop supporting the current SDK (both java and android) and provide a migration path for adopters to move to the new SDK. The plan is to deprecate the usage of v0.X beta SDK by H2 2025 to give the community enough time for migration. After that, Uber apps will stop supporting the deeplink SSO feature provided by the v0.X beta version of the SDK.

# Auth Flow changes
## Implicit grant flow will be dropped
It is insecure and token can be stolen by MITM attacks if there’s bad actor listening for the same deep link redirect which contains the access token.
## Auth code grant flow will be supported with 2 options

### Exchange auth code on the client (default)
SDK will perform the auth code → token exchange within the SDK using PKCE. It is an OAuth standard where the client app (this sdk) will generate a code challenge and verifier pair to prevent malicious apps from getting access to the oauth tokens as shown in the diagrams below
![Authorization Code Interception Attack](https://github.com/uber/rides-android-sdk/assets/1142433/f2d90676-1b38-4072-aa9b-31eb596f2632)
![PKCE Flow](https://github.com/uber/rides-android-sdk/assets/1142433/bbea9a5f-8a63-483d-b4cb-4b894f58a68f)

For more details please refer to the [rfc](https://datatracker.ietf.org/doc/html/rfc6749). We use the same pkce flow to signin to first party apps as well.
It has also been implemented in a sample app in the old sdk already [Auth Code flow changes to the 3P sdk](https://docs.google.com/document/d/1VMfvNSlbhtQp7VQa_oHBVOO6ZUhYWliSiWVb_wo3mJE/edit#heading=h.ly1ga6r2wx0u)

### Exchange auth code on backend (opt-in)
The SDK receives the auth code in the redirect URI and it is passedback to the 3P. From there it will be the 3P’s responsibility to exchange with their backend service.

# API Design
The proposed design pulls heavily from other existing OAuth solutions (Google SignIn SDK, AppAuth). The two main goals of this design are:

## Simplicity for the integrating client
The 3P should be able to initiate auth with as little effort as possible. UberAuth.login() is all that is required.
## Scalability
The ability to expand to different AuthProviders should not require significant changes to the SDK

Here’s the architectural diagram of the SDK
![SDK](https://github.com/uber/rides-android-sdk/assets/1142433/cf97bce2-d23e-4fac-a161-f87851425b2c)

### UberAuthClient
Singleton object serving as an entry point into the sdk. It will be used to preload any required components and provides a method to initiate the login flow

### AuthActivity
Launches the sso flow and handles the result to pass back to the third party. Can also be used to present any custom UI like progress spinner etc. (will not support custom theming from the third party)

### AuthManager
Orchestrator of the sso flow

### SsoLink
Pulls information from the AuthContext and provides helper methods to extract uri and the app to launch sso flow in

### AppDiscovery
Uses the app priority defined by the third party app to discover the best app to handle the sso flow

### AuthProvider
Executes the sso flow

### SsoFinishingNavigator
Callback to finish the sso flow and return the result or error to third party app

### SharedPreferences
Will be used to save tokens within the sdk.

![Data Classes](https://github.com/uber/rides-android-sdk/assets/1142433/41dbe1a2-31ca-4120-94c5-cc0474e197a2)

### AuthDestination
Config for how the third party wants to use the SSO flow. InApp will use custom tabs. CrossApp will use first party apps in the order of priority provided

### CrossApp
List of available first party apps that could be used for SSO

### AuthContext
Request config that third party uses to pass relevant config information

### AccessToken
Contains information about access token

### OAuthToken
Contains both accessToken and refreshToken.

### AuthResponse
Response to the third party after completing the SSO flow

### AuthException
Describes the exception if login was not successful


# Data Flow Diagram
![Data Flow Diagram](https://github.com/uber/rides-android-sdk/assets/1142433/c856b6b6-1e93-40be-8dc7-e6da40f232a2)

1. There will be 2 ways a 3P can integrate Uber SSO
    1. UberAuthClient - an entrypoint from 3P app to the SDK. It needs to be initialized before invoking the sso flow. 
    2. UberAuthButton - a custom button that 3P can add to their UX. This button will invoke the UberAuthClient’s login method
2. The login flow invocation starts the UberAuthActivity which will be responsible for any custom UI components (like progress spinner) provided by the sdk and passing the result back to the 3P app after the SSO has finished
3. AuthManager is responsible for orchestrating the SSO flow. It’s responsibility includes
    1. Discovering the app able to handle SSO (native Uber app or custom tabs or system webview)
    2. Initiating PAR if the prefill profile hint information is provided through the AuthRequestConfig
    3. Exchanging authCode for tokens via SessionVerifier if authType = TOKEN is used
4. AuthManager delegates to SsoLink to convert the AuthRequestConfig into a universal link and discover the app to launch SSO flow
5. PAR will be initiated if the prefill profile hint information is provided through the AuthRequestConfig
6. The backend receives pushed authorization request
7. And returns back the request_uri param
8. Complete the SSO flow with the app discovered in #4
9. Use the authCode returned from the backend to exchange for tokens.
10. UberAuthActivity will receive the tokens and use setResult api to return the token to the calling 3P activity