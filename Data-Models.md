    
# Main Data Structures
    List<UserIdentifier>
     |--String name
     |--String partnerId

    LoggedInAccount
     |--username
     |--password
     |--serverAddress
     |--partnerId
     |--List<UserIdentifier> collaboratees

    UserProfile
     |--Name
     |--PartnerId
     |--List<Address>
     |--List<ContactInfo>
     |--ContactHistory
     |--Timeline

#Sub-classes of above structures

    ContactLocator
     |--Parent class for both Address and Contact info.

Use ContactLocator as parent for Address and ContactInfo. That way we can have a ContactLocator field in Contact class.

    Address
     |--Fields for relevant data. Check what is returned from the API as a starting point

    ContactInfo
     |--Same as address. You can check the old code to see what data I'm currently getting. (Classes prefixed Gson are a good place to start) Basically though, type, id, and content.

    ContactHistory
     |--List<Contacts>
              |-ContactLocator
              |-Type
              |-Date
              |-Content

These are what I believe to be the main data models that will be needed. I believe the structures should use the Singleton pattern and persist throughout the apps life cycle. I'm not 100% sure that List<UserIdentifier> is needed as a main class. The app will have two lists of UserIdentifiers, one being search results (which isn't possible with the API currently), and the collaboratees for the current user. I don't know if the collaboratees list needs to exist anywhere outside the LoggedInAccount class yet. One option is:

    ListsOfProfiles
     |--List<UserIdentifier> searchResults
     |--List<UserIdentifier> collaboratees

Basically, we will always keep the details about the current user stored in LoggedInAccount. Then, when a specific profile is requested in the app, we will load UserProfile with the information for the profile that is being loaded in the ProfileDetails view.

Each of these 2 (or 3) classes will need it's own data repository with relevant implementations. I have begun implementing the repository for LoggedInAccount, but it's currently untested. Read up on the Repository Design Pattern for more info on this. 

See Issue #19 for relevant diagrams.