 # 🌍 Group Tripper
- [x] create react app include typescript

## Planning Features
- [x] create a trip
- [ ] add/invite other user as travellers and other planners
- [x] add waypoints 
- [ ] and routes (Start + end time, duration)
- [ ] add sleeping locations (Hotels)
- [x] publish finish travel plan with key informations
- [ ] share anyn. links to iterenary

## Itinerary Features
- [ ] time/date
- [ ] navigation links
- [ ] local weather + travel weather (flights/ferry)
- [ ] share with a private link: https://www.privacypatterns.org/patterns/Private-link

- [ ] add transportation
  - [ ] self-driven cars (who is driving in which car)
  - [ ] other transportation
  - [ ] ferries / flights / train

## group features
- [ ] notification on changes
- [ ] vote on changes
- [ ] vote on accomodations

- multiuser (websocket?)
## not Features
- [ ] Split expenses between all or parts of the group
- [ ] Group chat

## maybe features
- [ ] integrate Travel itenaries from other services
  - [ ] Furkot (-> API)
  - [ ] tripit (-> API)

# Mockup
https://precursorapp.com/document/Untitled-17592209504210
[![Precursor](https://precursorapp.com/document/Untitled-17592209504210.svg?auth-token=)](https://precursorapp.com/document/Untitled-17592209504210)

# Ressources
## Frontend
- [Tailwind CSS Components](https://tailwindcomponents.com/)
- [Awesome Tailwind CSS](https://github.com/aniftyco/awesome-tailwindcss)
- [Tailwind CSS Library](https://www.creative-tim.com/learning-lab/tailwind-starter-kit/documentation/react/alers)
- [React Query](https://react-query.tanstack.com/docs/overview)
- [Video on React Query](https://www.youtube.com/watch?v=Q4KbKFibrYA)

## Backend
- [node express typescript](https://developer.okta.com/blog/2018/11/15/node-express-typescript)
- [Mongoose w/ Typescript](https://medium.com/@tomanagle/strongly-typed-models-with-mongoose-and-typescript-7bc2f7197722)
- don't use, but look at it as inspiration: [express generator typescript](https://github.com/seanpmaxwell/express-generator-typescript)

## Map
- [openrouteservice API](https://openrouteservice.org/services/) / [openrouteservice JS repo](https://github.com/GIScience/openrouteservice-js)
- [leafletJS](https://leafletjs.com)
- [Map Tile Provider List](https://wiki.openstreetmap.org/wiki/Tile_servers)
- [GeoJSON Playground](http://geojson.io)
- [Map interaction (getting points by clicking) React, Leaflet, Typescript](https://dev.to/axelledrouge/how-to-create-the-base-of-a-map-with-reactjs-leaflet-and-typescript-268m)
- [Map Icons](https://github.com/mapshakers/leaflet-mapkey-icon)
- [GeoCode calculations](https://github.com/manuelbieh/geolib)

## Typescript
- [Cheatsheet](https://github.com/typescript-cheatsheets/react-typescript-cheatsheet)



---
#### Data
##### user

##### trip

##### stops

#### TechStack
**Backend**:
- NodeJS
- Typescript?
- Express
- Mongoose / **MongoDB**

**Frontend**:
- React
- Typescript
- React-Query (useQuery [fetching data with isLoading and isError], useMutation)
- Tailwind CSS
  - https://tailwindcss.com/components

#### Workflow
- Travis CI
- Github
  - git flow
  - don't push to master
  - review every PR
- Review Process
  -
---
**APIs**:
Map: [osm / leaflet](https://leafletjs.com/)
[open weather map](https://api.openweathermap.org/data/2.5/weather) / [Furkot Road Trip Planner](https://help.furkot.com/widgets/furkot-api.html) / [tripit](http://tripit.github.io/api/) / maps / local news


#### the others
  - [planify.io]()
  - [Prava](http://pravaapp.com/): has a lot of the above mentioned features but seems to be dead (not in the Playstore anymore, 1/5 Stars in AppStore)
  - [Travefy](https://travefy.com/): aims only at professional travel planners
  - [Furkot](furkot.com): very detailed functions on planning a trip, but (nearly) no focus on group travel
  ---

