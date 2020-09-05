### Here you can learn what is required for starting work with the API. 

First, you will need to create an application on bungie.net to get your API key. https://www.bungie.net/en/Application Then you can use that API key in the code below.

The core class is called DestinyAPI, this is where you set your api key, and optionally: the client id, secret, and oauth code.
```java
DestinyAPI api = new DestinyAPI().setApiKey("YOUR_API_KEY_HERE").setClientID("CLIENT_ID").setClientSecret("CLIENT_SECRET").setOauthCode("OAUTH_CODE");
```
DestinyAPI __has__ to be initialized prior to any of the features inside the API that make requests to Bungie.net. The Client id, client secret and oauth code only need to be used whenever oauth is in play, so to start you don't need to bother with them.

Let's say we wanted to get all users with the name dec4234
```java
for(BungieUser bu : api.getUsersWithName("dec4234")) {
	if(bu.isValidUser()) {
		System.out.println(bu.getDisplayName());
	}
}
```

It is good practice to check if the user is valid prior to getting information about them, as users can have an account on bungie.net without actually having any destiny profile information to get.

How about all of the members of a specific clan?
```java
for(BungieUser bu : da.getClan("Heavenly Mayhem").getMembers()) {
	if(bu.isValidUser()) {
		System.out.println(bu.getDisplayName() + " " + bu.getDaysSinceLastPlayed());
	}
}
```

Getting all of the members of a clan is a slow process, as it takes ~500ms per user in the clan. I am looking for ways to make these mass actions faster.