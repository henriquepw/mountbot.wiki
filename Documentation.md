## AWS Lex

There is four key concepts on AWS Lex:
 - Intents: An execution in response of a user natural language input
 - Utterances: Spoken or typed words that call an `Intent`
 - Slots: are input data needed to enforce an `Intent`
 - Fulfillment: Mechanism for the fulfillment of your `Intent`

### MountBot Intents
There was built some `Intents` in this application.
 
 - Welcome
 - Finally
 - MountComputer
 - RecommendNotebook
 - EvaluationNegative
 - EvaluationPositive

Each one leads to interactions with the user to ask things like what type of profile he/she has what computer pieces does he/she want. The following phrases are entries that we use to power the AWS Lex natural language comprehension engine.
  
 - hi
 - hello
 - Good Morning
 
 - bye
 - goodbye
 - I do not need anything else
 - not need anything

 - I want to buy a ​{Product}​
 - I want a {Product}
 - Buy a {Product}
 - Do you have a {Product}
  
 - send me complete computer options
 - send me a complete computer
 - complete computer suggestion
 - I would like a notebook
  
 - I want to set up the computer
 - I wish to set up the computer
 - I would like a set up the computer
 - show me how to set up my computer

Below are the possible paths a user can take during an interaction with the chatbot.

<img src="./assets/compact.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />

## Bot Examples

![](./assets/mountBot.gif)
![](./assets/searchBot.gif)


## Solution Architecture

<img src="./assets/architectureOverview.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />

## VTEX APIs

VTEX offers several [apis](https://developers.vtex.com/reference/get-to-know-vtex-apis) for integration with its virtual stores. To establish a connection with our computer store the **MountBot** has some AWS Lambda that calls the VTEX Search API.