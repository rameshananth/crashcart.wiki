# Welcome to the CHEEP wiki!

## What is CHEEP
CHEEP stands for Chat Engine for Easy Prototyping. Long, long ago, we tried writing a chatbot using the MS Bot Framework. Boy! Was that painful! We quickly tired of writing primitives using the Microsoft Bot Framework and wrapping each line in reams and reams of javascript code. We also grew tired of writing all the helper functions needed to make our chatbot talk to ServiceNow. To complicate matters, the code, the conversation and the 3rd party service helper libraries were all tightly integrated. Which meant that any change required us to change every single part of the chatbot code. A 100 iterations and best practices later we had a web framework on top of the MS-BotFramework called CHEEP. Think of CHEEP as the angular.js to HTML5. 

## What does it do
CHEEP allows you to separate the code, from the conversations; and the conversations themselves from the underlying systems and libraries that they talk to. Simply put, developers can augment CHEEP and make it interface to 3rd party libraries like ServiceNow or SalesForce without bothering about the dialogs that the chatbot is running or that agents are writing. This ensures that developers can create general purpose libraries for the Microsoft Bot Framework which can be shared across multiple projects. Similarly, agents can write dialogs which make use of these libraries, and map them to intents without writing a single line of code. The core developers who are writing the chatbot can then choose to pick and choose whichever language and framework that they want and can continue to keep optimizing the bot, without worrying about upseting the developers or the agents. 

## How is it organized
At it's core CHEEP consists of a chatbot that runs in server.js The server.js file looks for a set of dialog libraries to load, which can be found under the dialogs.js file. Each dialog library can be stored under the convs/ directory. Each dialog library can itself refer to 3rd party helper functions found under the core/libs/ directory. 

## How is the dialog.js file organized?
Simple it contains a single array called dialogs that lists the path to each dialog library that needs to be loaded. Each dialog library is independently stored under the convs/ directory. For e.g.: Dialogs that deal with the ServiceDesk can be organized as convs/ServiceDesk/helper.js. The dialogs.js would have a line that went:
    module.exports.dialogs=['./convs/ServiceDesk/helper.js',....]

## How are the dialog libraries in helper.js organized?
The dialog libraries consist of two parts.