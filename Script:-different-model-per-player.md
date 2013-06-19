This small tutorial is mirrored from [here](http://www.warsow.net/forum/thread/10640/1)

***
Warning: Do never modify the ca file itself. Copy and rename it to whatever you want before modifying it. The original gametypes must always stay unmodified.

This tutorial will show hot to assign models to entities, and more in particular, how to assign player models to different players. The use of a feature like this would more frequently be for making a class based gametype with so specific differences between players that is preferable to know which each player's class to the clarity of force models.

There are 2 basic things to learn in this tutorial. How to disable force models for 1 gametype, and how to assign a model to a cEntity object. The first one is a simple as disabling the force models option in the gametype descriptor.

As this tutorial continues from the tutorial 1, I will be refering to the ca gametype, so to the file basewsw/progs/gametypes/ca.as.

In the ca script, we are going to work in the gametype descriptor settings, which are set up at initializing the gametype, so we need to find the function GT_InitGametype.

Inside this function we see how the gametype descriptor is initialized, assigning the basic parameters that will guide the interal code decisions in many aspects, like what item types can be spawned, what will be their respawn times, if the gametype is team based, etc.

For the purpose of this tutorial we are interested in disabling force models, so we locate the option:

    gametype.canForceModels = true;


We change it to false.

The players will not see the player models they forced anymore, but the player model assigned by the server, which are, by now, the ones set by each client as their own player model in the player setup menu.

So we can proceed into the step 2 of our task, assigning the player model we want for each of the player classes. For the matters of this example, we will assign bigvic to the grunt class, monada to the spammer class and padpork to the camper class.

This time, we will create a function to update each client player model instead of adding our modification inside the respawn function (I'll explain why later). So, we open our gametype script file and find any space outside functions to create our own (I'm putting it the first after it says "LOCAL FUNCTIONS", right before CA_SetUpWarmup).

We declare a function that takes as parameter a cClient class object reference and returns nothing, and, in this example, we call it CA_UpdatePlayerModels. Looks like this:

void CA_UpdatePlayerModels( cClient @client )
{
}


The function asumes it will receive a valid reference to a cClient object, and will operate with it.

Assigning a model is made to cEntity objects using the method cEntity::setupModel( &cString filePath ). It wants the model file path relative to basewsw, and it does all the work for us.

All cClient objects can retrieve the cEntity object associated to the client by using the method cEntity @cClient::getEnt(). So we always have access to the client's entity and that's what we will use to assign the player model.

There are a few things to consider, tho. The first is that when we are assigning a player model we don't have to set the full path to the actual model file, but to the directory where the model is located. When asigning not-player model we will have to set the path to the model file, including it.

The second is that not all cEntitiy object types are able to display models of all types. For example, in our case, player models can only be displayed by cEntities of type ET_PLAYER or ET_CORPSE.

Setting up a entity with a md3 model would look like this:

    ent.type = ET_GENERIC;
    ent.setupModel( "models/effects/dash_burst.md3" );


Setting a player model, like this:

    ent.type = ET_PLAYER;
    ent.setupModel( "models/players/bigvic" );


The cEntity type doesn't affect us at this tutorial, because the entity we receive from the internal code is already displaying a player model, so it is already of type ET_PLAYER.

So, for writting our function, we repeat what we learnt at tutorial 1 about finding the client class:

void CA_UpdatePlayerModels( cClient @client )
{
    int myPlayerClass = GENERIC_GetClientClass( client );

    if ( myPlayerClass == PLAYERCLASS_SPAMMER )
    {
    }
    else if ( myPlayerClass == PLAYERCLASS_CAMPER )
    {
    }
    else if ( myPlayerClass == PLAYERCLASS_GRUNT )
    {
    }
}


And set a different player model for each of the classes.

void CA_UpdatePlayerModels( cClient @client )
{
    int myPlayerClass = GENERIC_GetClientClass( client );

    if ( myPlayerClass == PLAYERCLASS_SPAMMER )
    {
        // spammer looks like monada just because
        client.getEnt().setupModel( "models/players/monada" );
    }
    else if ( myPlayerClass == PLAYERCLASS_CAMPER )
    {
        // camper looks like a padpork cause he's slow
        client.getEnt().setupModel( "models/players/padpork" );
    }
    else if ( myPlayerClass == PLAYERCLASS_GRUNT )
    {
        // grunt looks like a bigvic because he loves rockets
        client.getEnt().setupModel( "models/players/bigvic" );
    }
}


That's it. We have a function that receives a cClient object and sets a different player model for each class. Now we just need to call our function so they are updated.

We did our changes for the player speeds at GT_playerRespawn, but in this case, doing them there would not be enough, because the player model of a client can not only be assigned at respawning by the internal code. The user could change his "model" cvar at any time and that would trigger a player model update at any give time.

So we need to update the player model at a function that is called continuously, and this function is GT_ThinkRules. It looks like this:

void GT_ThinkRules()
{
    if ( match.scoreLimitHit() || match.timeLimitHit() || match.suddenDeathFinished() )
        match.launchState( match.getState() + 1 );
    
    // print count of players alive and show class icon in the HUD
    
    cTeam @team;
    int[] alive( GS_MAX_TEAMS );
    
    alive[TEAM_SPECTATOR] = 0;
    alive[TEAM_PLAYERS] = 0;
    alive[TEAM_ALPHA] = 0;
    alive[TEAM_BETA] = 0;
    
    for ( int t = TEAM_ALPHA; t < GS_MAX_TEAMS; t++ )
    {
        @team = @G_GetTeam( t );
        for ( int i = 0; @team.ent( i ) != null; i++ )
        {
            if( !team.ent( i ).isGhosting() )
                alive[t]++;
        }
    }
    
    G_ConfigString( CS_GENERAL, "- " + alive[TEAM_ALPHA] + " -" );
    G_ConfigString( CS_GENERAL + 1, "- " + alive[TEAM_BETA] + " -" );
    
    for ( int i = 0; i < maxClients; i++ )
    {
        cClient @client = @G_GetClient( i );

        if ( match.getState() >= MATCH_STATE_POSTMATCH || match.getState() < MATCH_STATE_PLAYTIME )
        {
            client.setHUDStat( STAT_MESSAGE_ALPHA, 0 );
            client.setHUDStat( STAT_MESSAGE_BETA, 0 );
            client.setHUDStat( STAT_IMAGE_BETA, 0 );
        }
        else
        {
            client.setHUDStat( STAT_MESSAGE_ALPHA, CS_GENERAL );
            client.setHUDStat( STAT_MESSAGE_BETA, CS_GENERAL + 1 );
        }
        
        if( client.getEnt().isGhosting() || match.getState() >= MATCH_STATE_POSTMATCH )
        {
            client.setHUDStat( STAT_IMAGE_ALPHA, 0 );
        }
        else
        {
            client.setHUDStat( STAT_IMAGE_BETA, GENERIC_GetClientClassIcon( client ) );
        }
    }

    if ( match.getState() >= MATCH_STATE_POSTMATCH )
        return;

    for ( int i = 0; i < maxClients; i++ )
    {
        GENERIC_ChargeGunblade( @G_GetClient( i ) );
    }

    caRound.think();
}


We are interested in updating the player models of all clients that are playing and have a player model. In this function we see there are already several for loops that run through all the clients. We will add our change to the first one doing all clients. This one:

//... function code
    
    G_ConfigString( CS_GENERAL, "- " + alive[TEAM_ALPHA] + " -" );
    G_ConfigString( CS_GENERAL + 1, "- " + alive[TEAM_BETA] + " -" );
    
    for ( int i = 0; i < maxClients; i++ )
    {
        cClient @client = @G_GetClient( i );
        
// function code continues....


That code already found for us the cClient object reference, so all we have to do is using it to call our function, BUT, we have to keep in mind that we want to change only the models to the clients who are playing, not to the spectators nor to the dead players in team cam. So what we do is calling our function only to those players who are not in ghost state.

Ghost state is how we call a entity that isn't visible nor solid. So isn't interfering with the game physics nor visible to the players. Knowing if a entity is in ghost state can be made by calling the cEntity method "bool cEntity::isGhosting()".

So we go and add our call only if that client isn't ghosting

//... function code
    
    G_ConfigString( CS_GENERAL, "- " + alive[TEAM_ALPHA] + " -" );
    G_ConfigString( CS_GENERAL + 1, "- " + alive[TEAM_BETA] + " -" );
    
    for ( int i = 0; i < maxClients; i++ )
    {
        cClient @client = @G_GetClient( i );

        if( client.getEnt().isGhosting() == false )
        {
            CA_UpdatePlayerModels( client );
        }
        
// function code continues....


Done! Our classes will be easy to understand now, because all of them look different. You can save and go trying it yourself. :) 