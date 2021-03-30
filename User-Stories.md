# User Stories
## User_authentification_and_authorization 
### Questions: 
 * How do user's sign up? 
 
	 * Users can sign up from the splash page. 
 * How are passwords handled 
 
	 * Passwords are salted and enrypted and hashed when stored in the database 
### Acceptance Criteria: 
* Given that I am a Logged in user I want to interact with user_Authentification_and_Authorization 
	* As a Human User I want to be able to sign in with a password and email so that I can see my dogs pages 
	* As a Dog owner I want to be able to have my password be securely stored so that I can access my account safely 
	* As a Dog owner I want to be able to Add dogs to my page, update my page but not be able to for other (human) users so that I can have access to my information and autonomy over what is presented 
## Addadog 
### Questions: 
 * How can users add a dog? 
 
	 * On the users page there is a button which will redirect to a page with a form to fill out for the new dog. 
 * What information about the dog is stored? 
 
	 * A dogs name, age, you can add a little bio of the dog, breed and the owner's id 
 * How is the breed information generated? 
 
	 * The breed information is gathered from the dog api. 
### Acceptance Criteria: 
* Given that I am a Logged in user I want to interact with AddaDog 
	* As a User I want to be able to Add each of my dogs so that I can so that I can track each of their needs. 
	* As a User I want to be able to Add a dog photo so that I can be reminded of how cute they are 
	* As a Dog owner I want to be able to add information about my dog so that I can show off their personality 
## Dogexercise 
### Questions: 
 * How are Dog exercise recommended amounts generated? 
 ![breedgroupchart](https://fairmountpetservice.com/Blog/wp-content/uploads/2019/01/Dog-Group-Exercise-Needs.jpg)
	 * Dog exercise requirements are averaged from the size of the dog and what the breed is recommended. Breeds are assigned a point value (0-20). This is calculated by the recomended amount of daily exercise for that breed-group. You add an activity by clicking the add activity button on the nav bar. 
 * How do you add an activity? 
 
	 * If it is a strenuous activity ie (bike ride) it would be weighted higher than a leisurely walk. Exertion times time divided by 6 is the points for that day a 1 hour bike ride(exertion:2) would be worth 20 points which is the goal for a very active dog. 

### Acceptance Criteria: 
* Given that I am a Logged in user I want to interact with DogExercise 
	* As a User I want to be able to See how much exercise my dog has gotten over the week so that I can So that I can give them a little walk if needed or skip a hike if they've had too much 
	* As a Dog owner I want to be able to Add a reoccuring activity so that I can save time by adding daily events 
## Doghome 
### Questions: 
 * What information is on the Dog home page? 
 
	 * The Dog Home Page will have a picture of the dog, the activity level throughout the week and a place to add an activity 
 * Does it show the activities for the week 
 
	 * Yes, the dog home page has a graph of the exertion throughout the week. 
### Acceptance Criteria: 
* Given that I am a Logged in user I want to interact with DogHome 
	* As a User I want to be able to See the log of the dogs activites so that I can tell them if they haven't met their goals or if they are a 'good boy' 
	* As a User I want to be able to see if they've reached their goals so that I can allow them to get all the exersize they need 
	* As a Dog owner I want to be able to Add an activity if they have not reached their goal so that I can show off how adorable they are 
