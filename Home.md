Allow people to click on rectangles and write down what they want in it, and then I'll either make something that fulfills the request or build a way that allows other people to make it

Have a websocket messaging logic control layer that works sort of like redux that can communicate with multiple programming languages

Add a location map of the USA or globe so people can mark where they are from and what they worked on on what day

Have a way to upload pictures safely?

goals:
- make 9 by 9 grid of cards, and allow each card to be edited and saved
-- 2022-05-23: make single card ✓
-- 2022-05-20: make three html rows with three html columns in each row
- allow new cards to be added vertically and horizontally

- use storybook js for creating and testing individual components to allow non-programmers to interact with code
- find a way to drag and drop storybook js components onto screen

2022-05-18

- install nodejs ✓

2022-05-19

- clone empty repository onto local computer 2022-05-20: ✓
- use create react app 2022-05-21: ✓
- look for good react ui component inspiration = mui 2022-05-21: ✓
- install some sort of bootstrap compatible react component library = 2022-05-23: ✓ installed https://react-bootstrap.github.io/getting-started/introduction
-- can remove react bootstrap as bootstrap 5 no longer depends on jQuery, can use vanilla bootstrap
- installed video studio code ide = 2022-05-23: ✓
- also check mui for really nice bootstrap templates for admin style web pages and settings pages -- the graphics look reality nice and I like them. I'm hoping to learn the styling and apply something like it to my own website

- allow users to add more grid cells to write down more ideas
- allow for users to make their own new pages of grids
- allow users to write down their name someplace so you can view all the different people that wrote ideas down
- eventually allow users to make their own profiles and accounts via email, but I want part of the desire of this app to be able to use it without having to log in initially. Possibly use ip address tracking or cookies or local storage to detect if the same person is bank at the website without having them need to log in. I feel like users will like this, hopefully.

- allow users to have logic controls to have things happen. Possibly have a scripting language here? Or workflow diagrams? Feel like this part can get very complicated very quickly, but it's necessary for flexibility and functionality other than just displaying and storing arbitrary information
- allow for scheduled reminders for things, or for scheduled tasks to occur -- will probably need to have a calendar component in order to do this
- be able to view who else is visiting the same page as you, can see their mouse and what they're clicking on or typing in real time via websockets
- need a way to store file upload links without having to pay out the ass for online data storage. Hopefully can use other solutions for free or low cost
- this is probably one of my favorite features: let the user control a time input that will show what the website looked like at any given time, so you can roll back to previous versions instantly, bringing back the same individual components that only existed in that particular state with it's own data that existed at that particular time. Also be able to fast forward to view whatever you can see at any time. I know that redux can implement this concept very well, but it's tedious to implement the boilerplate over and over and the mechanisms to implement this do not have beginner friendly naming conventions or implementation ideas. It's an uncomfortable learning curve to learn redux in my opinion, and it definitely has a cost in coding speed and complexity.
- need to have a debugging tool or logging tool somewhere to indicate when bugs or errors occur
- would like to be able to make goal boards or idea or dream board so that people can practice making their ideas a concrete reality to help improve attitude and confidence through practice. Setting small and attainable goals that you can reach successfully frequently will help improve motivation and morale -- compare to avalanche rescue dogs or rubble rescue dogs
- allow users to create their own databases and spreadsheets via nosql or json friendly flexible technology
- have a user controlled music playlist