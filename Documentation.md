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


## Monthly cost table
| Amazon Service         | Free Plan                           | Estimated by user access | Free User Limit | Unit cost                          | Cost of 1k users/month | Cost of 50k users/month | Cost of 100k users/month |
| ---------------------- | ----------------------------------- | ------------------------ | --------------- | ---------------------------------- | ---------------------- | ----------------------- | ------------------------ |
| Lex                    | 10k text requisitions per month*    | 10 requisitions          | 1.000           | 0,00075 USD                        | 7,50 USD               | 375,00 USD              | 750,00 USD               |
| Lex                    | 10k voice requisitions per month*   | 10 requisitions          | 500             | 0,004 USD                          | 40,00 USD              | 2.000,00 USD            | 4.000,00 USD             |
| Amazon Polly           | 5M characters per month*            | 300 characters           | 16.664          | 4 USD per million of characters    | 4,00 USD               | 60,00 USD               | 120,00 USD               |
| Lambda                 | 1M requisitions per month           | 10 requisitions          | 100.000         | 0,00000020 USD                     | 0                      | 0                       | 0                        |
| Lambda                 | 400k seconds of CPU Usage per month | 1 second                 | 400.000         | 0,0000002083 USD per 100ms (128MB) | 0                      | 0                       | 0                        |
| Key Management Service | 20k requisitions per month          | 1                        | 20.000          | 0,000003 USD                       | 0                      | 0,15 USD                | 0,30 USD                 |
| Cognito                | 50k MAUS per month                  | 1                        | 50.000          | 0,0055 USD                         | 0                      | 0                       | 550,00 USD               |
| Cloud Front            | 2M requisitions per month*          | 10 requisitions          | 200.000         | 0,01 USD                           | 100,00 USD             | 500,00 USD              | 1.000,00 USD             |
| Cloud Formation        | 1k requisitions per month           | 10 requisitions          | 100             | 0,0009 USD                         | 9,00 USD               | 450,00 USD              | 900,00 USD               |
| Amazon S3              | 5GB*                                | -                        | -               | 0,0023 USD/GB                      | 0,0023 USD             | 0,115 USD               | 0,23 USD                 |
|                        |                                     |                          |                 | Voice Total                        | 153,00 USD             | 3.310,26 USD            | 6.570,53 USD             |
|                        |                                     |                          |                 | Chat Total                         | 116,50 USD             | 1.325,26 USD            | 3.200,53 USD             |
*For the first year of usage

## Solution Architecture

<img src="./assets/architectureOverview.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />

## VTEX APIs

VTEX offers several [apis](https://developers.vtex.com/reference/get-to-know-vtex-apis) for integration with its virtual stores. To establish a connection with our computer store the **MountBot** has some AWS Lambda that calls the VTEX Search API.