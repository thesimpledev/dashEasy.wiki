#### Background and Overview
`Dash Easy` is a chrome extension which helps keep your day centered and moving forward by having integral information about your day, all in one dashboard.

#### Functionality and MVP
>###### Background Cycling
- [ ] Changeable high resolution backgrounds
>###### Journaling
- [ ] Create entries
- [ ] Save entries
- [ ] View previous entries
- [ ] Edit previous entries
>###### Todos
- [ ] Create todos
- [ ] Mark todos complete
- [ ] Delete todos
>###### Water Intake Tracking
- [ ] Add ounces to total
- [ ] Remove ounces from total
- [ ] Clear total
- [ ] See visual feedback after hitting 100oz
>###### Weather Tracking
- [ ] Show current weather and location

#### Architecture and Technologies
* Vanilla Javascript for handling crud operations on resources
* `Local Storage API` for persisting data across tabs
* `Geolocation API` for pulling weather at users location
* `Unsplash API` for implementing background cycling
* `OpenWeatherMap API` for implementing current weather

#### Development Timeline
##### Day 1:
- [ ] Setup base project
- [ ] Implement todos completely w/ persistence

##### Day 2:
- [ ] Implement journaling completely w/ persistence

##### Day 3:
- [ ] Implement water intake completely w/ persistence

##### Day 4:
- [ ] Implement weather tracking completely

##### Day 5:
- [ ] Implement background cycling completely