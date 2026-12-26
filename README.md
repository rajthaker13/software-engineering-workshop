# PollMe

PollMe is a social polling app built in a software engineering workshop with React Native and Expo SDK 46. People can ask a question, vote in the feed and explore trending or nearby polls.

<img src="docs/create-poll.jpg" width="390" alt="PollMe form asking when to hold a workshop with three time choices">

*Local React Native Web render of the Create Poll screen with a sample question. Firebase and location services were stubbed.*

## From question to results

1. [CreatePollScreen](screens/CreatePollScreen.js) checks for a title and at least two filled options. It requests foreground location permission and saves the location with the poll in Firestore. Denying permission stops submission.
2. [Poll](components/home/Poll.js) records the choice on the poll and in the voter’s history. [Answer](components/home/Answer.js) switches from a voting button to a results bar.
3. [SearchScreen](screens/SearchScreen.js) sorts trending polls and calculates distance for nearby results. The [search bar](components/search/SearchBar.js) uses Algolia indexes for polls and users.

## Workshop archive

[App.js](App.js) defines the navigation stack and tabs. Rebuilding the app requires a toolchain compatible with [Expo 46 and React Native 0.69](package.json), Firebase Authentication, Firestore and the search indexes. Use fictional accounts and mock coordinates for testing. The client writes votes to two documents separately, so a failed write can leave the counts and voting history out of sync.
