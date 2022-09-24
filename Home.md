**EXPO GO URL:** exp://exp.host/@lukasmod/lm-gitcheck-user

App partially powered by ignite  [InfiniteRed/Ignite](https://github.com/infinitered/ignite)

### Libraries

* expo
* eslint, prettier, husky, typescript
* react-navigation 6
* mobx (root for multiple stores, local stores instead useState)
* typescript
* apisauce
* jest, react-native-testing-library

### Features

* search for git users (free github REST api, there is a limit so if its reached, please wait a moment)
* showing loader while loading, error and empty states, input validation
* search input uses lodash.debounce function to reduce number of get requests while typing 
* pull to refresh for search list
* press on item to navigate to repo details
* custom fonts, icon, splash screen
* header created with react-navigation
* helper unit test with jest
* component <RepoItem> tests with react-native-testing-library

![search_results](https://lh3.googleusercontent.com/d/1IyHIUwmD9rTjMnX_11yaTNBYwyJcufff | width=100)
![details](https://lh3.googleusercontent.com/d/1FQ94OpAZP7Vrl09rwt47nrM3vmRHnwnA | width=100)
![no_results](https://lh3.googleusercontent.com/d/19zd-M0GjwYjyCBdm9luxKSqhcrOfYN2f | width=100)
![error](https://lh3.googleusercontent.com/d/1KvxrtXx8ElArla0AFepz91g7JlFzwTwa | width=100)

<img src="https://lh3.googleusercontent.com/d/1IyHIUwmD9rTjMnX_11yaTNBYwyJcufff" alt="search_results" width="300">
<img src="https://lh3.googleusercontent.com/d/1IyHIUwmD9rTjMnX_11yaTNBYwyJcufff" alt="search_results" width="300">

