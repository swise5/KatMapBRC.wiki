The following gives an example of how to connect an RShiny app to the Firebase backend.

### Establishing the connection

RShiny allows for the insertion of JavaScript code. **Please remember to substitute your own key information**. 

In this example, the user signs in anonymously: make sure that the sign-in makes sense relative to the database rules you have set up in your Firebase project.

    var myDb = 'my_database_path_name';
    shinyjs.FB = function(){
        var config = {
            apiKey: 'my_key',
            authDomain: 'myfbproject.firebaseapp.com',
            databaseURL: 'https://myfbproject-testing.firebaseio.com',
            projectId: 'myfbproject
            storageBucket: 'myfbproject.appspot.com',
            messagingSenderId: 'id
            appId: 'app_id',
            measurementId: 'measurement_id'};

        firebase.initializeApp(config);
    
        firebase.firestore().enablePersistence({synchronizeTabs:true})
        .then(function() 
        {return firebase.auth().signInAnonymously();});
    
        var dbRef = firebase.database().ref(myDb);

        <<doing the stuff you want to do with this connection>>
        };
